# Lab 9: Secure Connectivity, Authentication and Access in Azure HorizonDB

**Estimated duration:** 45 minutes

## Scenario

CartWise Retail launched the returns service in Lab 7 and stabilized performance in Lab 8. The holiday season is now only weeks away, and the company's security team has completed a review of the shared HorizonDB cluster. The review follows the Zero Trust principles in the Microsoft Learn article *Secure your Azure HorizonDB*: verify explicitly, use least privilege access and assume breach.

**The problem.** The review found four issues:

- Everything connects as the cartwise administrator: the returns API, the listener, support tools and the regional returns managers. A bug or a leaked password in any of them exposes the whole database.

- In Lab 7, you allowed public access from any Azure service. That firewall rule uses the address 0.0.0.0 and accepts connections from Azure services that belong to other customers.

- Nobody has checked which TLS version clients negotiate, or whether passwords are stored as SCRAM hashes.

- Any returns manager can read, and change, every other manager's returns.

**The solution.** You harden the same cluster layer by layer. You remove the broad firewall rule, require TLS 1.3, move password authentication to SCRAM-SHA-256, replace the administrator login with least-privilege roles, and use row-level security so each returns manager sees only their own returns. Finally, you run the Lab 7 API as a restricted role and prove that it still works.

## Objectives

After you complete this lab, you will be able to:

- Restrict network access to an Azure HorizonDB cluster by using firewall rules.

- Verify TLS encryption and require TLS 1.3 for client connections.

- Configure SCRAM-SHA-256 and verify the authentication type of each role.

- Create least-privilege roles and revoke default public privileges.

- Use row-level security so each user reads only the rows they own.

- Run an application as a restricted role instead of the administrator.

> [!Note]
> This lab reuses the cluster, the **cartwise-pg** parameter group, the cartwise database and the retail schema from Lab 7. You do not deploy a new cluster. Because the cluster uses a custom parameter group, you change every parameter in this lab in **cartwise-pg**, not on the cluster itself.

## Exercise 0: Verify the shared cluster

In this exercise, you confirm that the Lab 7 environment is available and look at the roles that exist before you harden anything.

### Task 1: Connect and list the roles

1. Open Visual Studio Code, select the **PostgreSQL** extension, and connect to the **cartwise** database connection that you created in Lab 7.

2. If the Lab 7 returns API or the listener is still running in a terminal, select the terminal and press **Ctrl+C** to stop it. You restart the API later in this lab.

3. Open a new query window and run the following queries one at a time:

   ```sql
   SELECT current_user, current_database();

   SELECT rolname FROM pg_roles WHERE rolname !~ '^pg_' ORDER BY rolname;

   SELECT count(*) AS returns FROM retail.returns;
   ```

4. Review the results. The current user is **cartwise**, and the role list includes **azure_pg_admin**, **azuresu** and **cartwise**. The cartwise login is a member of azure_pg_admin, but it is not a superuser. The returns table contains rows from Lab 7.

   ![](media/image1.png)

   ![](media/image2.png)

   ![](media/image3.png)

## Exercise 1: Restrict network access

Network controls decide which clients can reach the cluster before any login is checked. In this exercise, you review the Lab 7 firewall and remove the rule that is too broad.

### Task 1: Review the firewall rules

1. In the Azure portal, open the cluster **cartwise@lab.LabInstance.Id**.

   ![](media/image4.png)

2. In the resource menu, under **Settings**, select **Networking**.

   ![](media/image5.png)

3. Review the firewall rules. You should see the rule for your client IP address, and the option **Allow public access from any Azure service within Azure to this cluster** is selected. You selected it in Lab 7.

   > [!Important]
   > The Azure services option creates a firewall rule whose start and end IP addresses are both 0.0.0.0. That rule allows connections from IP addresses allocated to any Azure service or asset, including the subscriptions of other customers. It is the first finding in the security review.

   ![](media/image6.png)

### Task 2: Remove the broad rule

1. Clear **Allow public access from any Azure service within Azure to this cluster**. And then select **Save**.

   ![](media/image7.png)

2. In Visual Studio Code, run `SELECT 1;` in the cartwise query window to confirm that your own access still works.

   ![](media/image8.png)

**Expected result:** a single firewall rule for your client IP address and no 0.0.0.0 rule.

> [!Note]
> Your Lab 7 API and listener run on your own computer, so they connect from your client IP address and keep working. A production service that runs in Azure should connect through a private endpoint instead of a public firewall rule.

**Checkpoint:** Only an approved IP address can reach the public endpoint. Private endpoints use Azure Private Link to keep traffic on the Microsoft backbone network. Creating a private endpoint does not turn off public access. To allow only private connections, set the cluster's public access setting to **Disabled** after the private endpoint works. Each private endpoint reaches one endpoint only, so the read-only endpoint needs its own.

## Exercise 2: Encrypt data in transit

TLS protects data between the client and the cluster. In this exercise, you confirm that every connection is encrypted, and then require the newest protocol version.

### Task 1: Verify that TLS is enforced

1. Run the following query to see the TLS version and cipher that protect your session:

   ```sql
   SELECT version, cipher, bits
   FROM pg_stat_ssl
   WHERE pid = pg_backend_pid();
   ```

   **Expected result:** one row that shows TLSv1.2 or TLSv1.3. Record the version.

   > [!Note]
   > The Lab 7 API and listener already request encryption, because their connection settings include sslmode=require.

### Task 2: Require TLS 1.3

Azure HorizonDB supports TLS 1.2 and TLS 1.3, and it rejects TLS 1.0 and 1.1. If all of your clients support TLS 1.3, set it as the minimum version.

1. In the Azure portal, open your cluster. Under **Settings**, select **Parameters**, and confirm that the parameter group is **cartwise-pg**.

2. Open the **cartwise-pg** parameter group, search for ssl_min_protocol_version, set the value to **TLSv1.3**, and then select **Save**.

   ![](media/image9.png)

   ![](media/image10.png)

   ![](media/image11.png)

3. In Visual Studio Code, disconnect and reconnect the cartwise connection so that you start a new session, and then run the following queries:

   ```sql
   SHOW ssl_min_protocol_version;

   SELECT version, cipher, bits
   FROM pg_stat_ssl
   WHERE pid = pg_backend_pid();
   ```

   **Expected result:** TLSv1.3 for both queries.

   ![](media/image12.png)

## Exercise 3: Move password authentication to SCRAM-SHA-256

SCRAM is a challenge-response protocol that prevents password sniffing and stores passwords as hashes. In this exercise, you turn on SCRAM and make sure the existing administrator password is stored the new way. You enforce SCRAM only at the end of the lab, after every login has been verified.

### Task 1: Check the current state

1. In the cartwise query window, run the following queries:

   ```sql
   SHOW password_encryption;
   ```

   ![](media/image13.png)

2. Record the values. If the administrator shows **MD5**, its password was stored before SCRAM was turned on.

### Task 2: Turn on SCRAM

1. In the Azure portal, open the **cartwise-pg** parameter group.

2. Search for password_encryption, set the value to **SCRAM-SHA-256**, and then select **Save**.

   ![](media/image14.png)

3. Search for scram to find the parameter that lists the accepted password authentication methods. In some versions of the portal it is named azure.accepted_password_auth_method. Make sure **SCRAM-SHA-256** is selected, keep the existing methods selected for now, and then select **Save**.

   > [!Important]
   > If you select only SCRAM-SHA-256 now, any login whose password is stored as MD5 cannot connect. Enforce SCRAM only after you update all passwords and verify them (Exercise 6). These settings are dynamic and do not require a restart.

4. In the cartwise query window, run the following query:

   ```sql
   SHOW password_encryption;
   ```

   ![](media/image15.png)

   **Expected result:** scram-sha-256.

### Task 3: Rehash the administrator password

A password keeps the format it had when it was set, so you set it again.

1. Run the following commands. The password is the same as before, so the connections you already have keep working:

   ```sql
   ALTER ROLE cartwise PASSWORD 'Password@123!';
   ```

   ![](media/image16.png)

   **Expected result:** cartwise shows **SCRAM-256**.

   > [!Note]
   > If the password change fails or the administrator still shows MD5, use **Reset password** on the cluster **Overview** page in the Azure portal.

## Exercise 4: Roles and least privilege

The returns API and the returns managers must not use the administrator login. In this exercise, you remove default public privileges and create roles that have only the permissions their work needs.

### Task 1: Remove default privileges

1. In the cartwise query window, run the following commands:

   ```sql
   REVOKE ALL ON DATABASE cartwise FROM PUBLIC;
   REVOKE CREATE ON SCHEMA public FROM PUBLIC;
   REVOKE ALL ON SCHEMA retail FROM PUBLIC;

   REVOKE EXECUTE ON FUNCTION retail.decide_return(int, boolean, text) FROM PUBLIC;
   REVOKE EXECUTE ON FUNCTION retail.expire_stale_returns(int) FROM PUBLIC;
   REVOKE EXECUTE ON PROCEDURE retail.refresh_return_stats() FROM PUBLIC;
   ```

   The first command stops roles from connecting to the database unless you grant access on purpose. The next two commands close the public and retail schemas to everyone you have not named. The last three commands stop every role from running your business functions, because functions are executable by PUBLIC by default.

   > [!Note]
   > Newer PostgreSQL versions already withhold CREATE on the public schema. Running the statement keeps the intent explicit. The pg_cron jobs from Lab 7 run as cartwise, which owns the objects, so they are not affected.

   ![](media/image17.png)

### Task 2: Create the roles

A group role holds the permissions, and each person gets a login that belongs to the group. The API gets its own login, so you can change or revoke it without touching people.

1. Run the following commands:

   ```sql
   CREATE ROLE returns_managers NOLOGIN;

   CREATE ROLE maya LOGIN PASSWORD 'Mgr@Pass123!';
   CREATE ROLE omar LOGIN PASSWORD 'Mgr@Pass123!';
   GRANT returns_managers TO maya, omar;

   CREATE ROLE returns_api LOGIN PASSWORD 'Api@Pass123!';
   ```

   maya and omar are two regional returns managers. Because password_encryption is now SCRAM-SHA-256, these passwords are stored as SCRAM hashes from the start. The lab passwords are shown for convenience. Use strong, unique secrets in production.

   ![](media/image18.png)

### Task 3: Grant the minimum privileges

Managers and the API need to decide returns, and nothing more. The API additionally searches products and creates returns.

1. Run the following commands:

   ```sql
   -- Shared by managers and the API
   GRANT CONNECT ON DATABASE cartwise TO returns_managers, returns_api;
   GRANT USAGE ON SCHEMA retail TO returns_managers, returns_api;
   GRANT SELECT ON retail.returns TO returns_managers, returns_api;
   GRANT UPDATE (status) ON retail.returns TO returns_managers, returns_api;
   GRANT INSERT ON retail.ops_log TO returns_managers, returns_api;
   GRANT USAGE ON SEQUENCE retail.ops_log_log_id_seq TO returns_managers, returns_api;
   GRANT EXECUTE ON FUNCTION retail.decide_return(int, boolean, text)
     TO returns_managers, returns_api;

   -- API only
   GRANT SELECT ON retail.products, retail.orders TO returns_api;
   GRANT INSERT ON retail.returns TO returns_api;
   GRANT USAGE ON SEQUENCE retail.returns_return_id_seq TO returns_api;
   ```

   The UPDATE (status) grant is a column-level privilege. Managers and the API can change the status of a return, but no other column. Neither role can delete rows, create objects or read the order tables, except that the API can read orders to create a return.

   ![](media/image19.png)

2. Check the grants on the returns table:

   ```sql
   SELECT grantee, privilege_type
   FROM information_schema.role_table_grants
   WHERE table_schema = 'retail' AND table_name = 'returns'
     AND grantee IN ('returns_managers', 'returns_api')
   ORDER BY grantee, privilege_type;
   ```

   ![](media/image20.png)

   **Expected result:** SELECT for both roles, and INSERT for returns_api only. Column-level grants appear in information_schema.column_privileges.

## Exercise 5: Row-level security and a least-privilege API

Permissions decide which tables a role can use, but not which rows. In this exercise, you assign returns to managers, use row-level security (RLS) so each manager sees only their own, and run the Lab 7 API as the restricted returns_api role.

### Task 1: Assign returns to managers

1. In the cartwise query window, run the following commands to add an owner column and spread the existing returns between the two managers:

   ```sql
   ALTER TABLE retail.returns ADD COLUMN assigned_to text;

   UPDATE retail.returns
   SET assigned_to = CASE WHEN return_id % 2 = 0 THEN 'maya' ELSE 'omar' END;

   SELECT assigned_to, count(*) FROM retail.returns GROUP BY 1 ORDER BY 1;
   ```

   ![](media/image21.png)

2. Create one open request for each manager, and then record both return_id values:

   ```sql
   INSERT INTO retail.returns (order_id, refund_amount, metadata, assigned_to)
   SELECT order_id, order_total,
          '{"reason": "damaged", "channel": "web", "photos": 1}', 'maya'
   FROM retail.orders ORDER BY order_total DESC OFFSET 2 LIMIT 1
   RETURNING return_id, assigned_to;

   INSERT INTO retail.returns (order_id, refund_amount, metadata, assigned_to)
   SELECT order_id, order_total,
          '{"reason": "wrong_size", "channel": "mobile", "photos": 0}', 'omar'
   FROM retail.orders ORDER BY order_total DESC OFFSET 3 LIMIT 1
   RETURNING return_id, assigned_to;
   ```

   > [!Note]
   > The expiry job from Lab 7 expires requests that wait more than 10 minutes. If a decision later fails with already expired, run these two inserts again and use the new IDs.

   ![](media/image22.png)

### Task 2: Turn on row-level security and create the policies

1. Run the following commands:

   ```sql
   ALTER TABLE retail.returns ENABLE ROW LEVEL SECURITY;

   CREATE POLICY manager_own_returns ON retail.returns
     TO returns_managers
     USING (assigned_to = current_user);

   CREATE POLICY api_all_returns ON retail.returns
     TO returns_api
     USING (true) WITH CHECK (true);
   ```

   ![](media/image23.png)

   The first policy applies to members of returns_managers. It allows a row only when its assigned_to value matches the signed-in user, and the USING clause also acts as a check on updates. The second policy lets the API see every return, because it serves all customers. With RLS on, a role that has no matching policy sees no rows.

### Task 3: Test as a returns manager

1. In Visual Studio Code, select **+ Add connection**, and then enter the following values:

   | **Setting**         | **Value**                                    |
   |---------------------|----------------------------------------------|
   | Server name         | The primary endpoint that you saved in Lab 7 |
   | Authentication Type | Password                                     |
   | Username            | +++maya+++                                   |
   | Password            | +++Mgr@Pass123!+++                           |
   | Database            | cartwise                                     |
   | Connection Name     | maya-cartwise                                |

   ![](media/image24.png)

   Select **Test connection**, select **Save & Connect**, and then select **New Query**.

   ![](media/image25.png)

2. In the **maya-cartwise** query window, run the following queries one at a time. Replace \<maya-return-id\> and \<omar-return-id\> with the IDs from Task 1:

   ```sql
   SELECT assigned_to, count(*) FROM retail.returns GROUP BY 1;

   SELECT * FROM retail.decide_return(<omar-return-id>, true, 'maya');

   UPDATE retail.returns SET status = 'approved' WHERE assigned_to = 'omar';

   SELECT * FROM retail.decide_return(<maya-return-id>, true, 'maya');

   DELETE FROM retail.returns WHERE return_id = <maya-return-id>;

   SELECT count(*) FROM retail.orders;

   CREATE TABLE retail.scratch (id int);
   ```

   ![](media/image26.png)

   **Expected results:**

   - The first query returns only maya's returns.

   - Deciding Omar's return fails with return ... not found, because RLS hides the row from Maya.

   - The UPDATE reports **0 rows**, because no row of Omar's is visible to her.

   - Deciding Maya's own return succeeds, and the status is **approved**.

   - The DELETE, the query on retail.orders and the CREATE TABLE statement all fail with permission denied.

3. In the **cartwise** (administrator) query window, run the following queries:

   ```sql
   SELECT assigned_to, count(*) FROM retail.returns GROUP BY 1;

   SELECT * FROM retail.ops_log ORDER BY log_id DESC LIMIT 3;
   ```

   **Expected result:** both managers appear with all of their returns, and the audit log shows the decision that Maya made. The same query returns a different answer for each user, and the application code did not change. The administrator is the table owner, so the policy does not filter it.

   > [!Note]
   > The p_approver value in decide_return is free text, so a manager could type someone else's name. A stricter version of the function would record current_user instead. This is a good follow-up improvement for production.

   ![](media/image27.png)

**Checkpoint:** The database enforces who can see and change which rows. Even if an application has a bug, a manager cannot read or decide another manager's returns.

## Summary

In this lab, you hardened the CartWise returns platform on Azure HorizonDB layer by layer, following the Zero Trust principles. You removed the firewall rule that accepted any Azure service, confirmed that every connection is encrypted and required TLS 1.3. You moved password authentication to SCRAM-SHA-256, replaced administrator access with least-privilege roles and revoked default public privileges. You used row-level security so each returns manager sees and decides only their own returns, and you ran the Lab 7 API as a restricted role with no change to its code. Finally, you enforced SCRAM only after verifying every login.
