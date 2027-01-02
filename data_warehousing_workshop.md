## Badge 1 - Data Warehousing Workshop
  
#### Snowflake offers these benefits because it is a cloud-based to a company:
- No software installations to be carried out by Tsai and her coworkers (or you and yours)
- No hardware purchases and/or software upgrades or maintenance windows for Tsai and her coworkers (or you and yours)

#### Why a trial account?
- For Snowflake trial account, when using a job account, you can't use all of snowflake's features.
- Using a trial account, you can access all of snowflake's features and also if you mess up, you don't need to worry about anything.
- Snowflake changes all the time, especially the UI. Essentials workshops are designed for people to be self-directed, so try out and explore to get the task done!
- ask questions in the forums or sign-up for an instructor lead course to get answers from instructors.

### UI has changed!
- Snowsight is snowflake's UI
- The UI (particularly, the Navigation sidebar) changes regularly due to product updates and improvements, occasionally without much forewarning.
- This trial account is where you'll be doing ALL YOUR LAB WORK for this workshop.

### Creating and Exploring a Database
- for creating a new database, go to workspaces -> create new workspaces, make an untitled.sql file, then run this sql command:
  
`
CREATE DATABASE DEMO_DB
`

- explore the database schema and information (2 schemas), 64 tables and some of it is varchar, timestamp, roles, boolean variables, arrays, objects, etc
- owner is `ACCOUNTADMIN`

### Transferring Ownership of Database to SYSADMIN role
- go to the 3 bullets at the top then transfer ownership to `SYSADMIN`
- this means that `ACCOUNTADMIN` and `SYSADMIN` has ownership to the DEMO_DB database
- `ACCOUNTADMIN` owns the `SYSADMIN` role, so it has ownership rights, but indirectly and also `ACCOUNTADMIN` owned the database originally because it was the role setting during database creation
- We can also switch our system role back to SYSADMIN
  
### Identity vs Access

Identity: is about who you are. If you can prove your identity, that's called being authenticated

Access: is about What you are allowed to see/Do. If you have the right to access something, that's called being authorized. 

They are separate processes, think of it like:

- a human named Tsai has to prove who she is and why she needs access, the authenticator can then let them in if she knows the password and other secret credentials. Now she is TYANG (user) inside of snowflake
- if TYANG wants to use a certain aspect or access data in snowflake, the Authorizer will have to give her privileged access. This is due to RBAC (Role based access control)
- roles are assigned to users, so the authorizer can allow or deny her task based on her current role. 

### Changing your Role setting
- All users get assigned to a Public role
- as a trial account, you have the ACCOUNTADMIN and by default have SECURITYADMIN, SYSADMIN, and USERADMIN through RBAC inheritence.
- different people in a company will have different roles, etc.
- think of roles as hats, where ACCOUNTADMIN can see and do anything
- SECURITYADMIN and USERADMIN admin are for gatekeeping the database
- SYSADMIN is the hat for creating. SYSADMIN role is used to create tables, databases, warehouses, etc.
- There's 1 other role, ORGADMIN. Org admin role can create new snowflake accounts, and can configure very high level settings

### DAC (Discretionary Access Control)
- It's like google docs view created
- You own nit, you can choose who to share it with
- Except the owner isn't the user, it's the role
- The role controls which other roles can see things
- The SYSADMIN role can decide whether or not a certain role can do things with a certain table?

### Default Role Assignment
- DEFAULT ROLE is a user setting designed for convenience.
- Each USER has a role assigned as their default, the default role that has been assigned to the trial account is ACCOUNTADMIN role.
- Every time you log into Snowflake, the role is set to ACCOUNTADMIN

### Warehouses in Trial Account

- In Snowflake, data is held in databases and any processing of data is done by something called a "warehouse."
- The terminology is a is that think of a warehouse as a special kind of database, not as a compute engine. Only snowflake calls computing engines "warehouses"
- when your trial account was created, three compute resources (a.k.a "warehouses") were created for you.
- COMPUTE_WH is owned by ACCOUNTADMIN (will be used in this for lab work)
- SNOWFLAKE_LEARNING_WH is owned by ACCOUNTADMIN. This is a default warehouse granted to new accounts (not used)
- a third warehouse is called SYSTEM$STREAMLIT_NOTEBOOK_WH. This one is used by Snowflake to do any work required by streamlit apps and notebooks you create and run.
- You can transfer the COMPUTE_WH warehouse to SYSADMIN by 3 buttons at the top -> transfer ownership -> select line -> select role -> SYSADMIN -> then Transfer.

### Data Containers
- Folders, Files and Sheets form a hierarchy of data containers
- Database systems have similiar hierarchies
- Collection of tables are schemas, collection of schemas are databases

### Setting up Database and Schemas
- Set role to SYSADMIN, create new database named GARDEN_PLANTS, drop public schema and then create FRUITS, FLOWERS, AND VEGGIES schema
- Every .sql file has 4 dropdown menus near the top. Two are in the upper right corner and two are close to the first line of code.
- When you click the RUN button, the code that will run is based on 2 things, the position of the cursor when you click RUN, and the semi-colons in the worksheet
- A RUN will cover everything in a single statement. A Single statement is from one semi-colon to the next.
- The most recent statement you have RUN will have a blue bar next to it

### Running SHOW commands
- object pickers help you locate and pick objects. "Objects" is a generic terms for databases, schemas, tables, views, etc
- SHOW DATABASES and SHOW SCHEMAS just show the details of schemas and databases
- When we change the DB context (let's say it's to SNOWFLAKE database), and run show schemas, it shows the schemas in the account.

### Tables, Data Types, and Loading Data
- Uses data modelling and normalization. Add an ID table, with a root depth code for each root depth name.
- Classify each column on the type of data (like number, text, data types) and also decide on the maximum length
- To create a root_depth table, we need to create a sql file, which has this code below:

```
create or replace table ROOT_DEPTH (
    ROOT_DEPTH_ID number(1),
    ROOT_DEPTH_CODE text(1),
    ROOT_DEPTH_NAME text(7),
    UNIT_OF_MEASURE text(2),
    RANGE_MIN number(2),
    RANGE_MAX number(2)
);
```
- Then you have to make sure the role, database, warehouse, and schemas are correct (focus on VEGGIES)
- Create ROOT DEPTH table, and if you named it wrong, you can use `alter table` and `rename` function.
- You can also view the definition of the table. Snowflake made changes to the SQL, like converting text data to VARCHAR, and also added a comma and digit t orepresent the number of decimals in each NUMBER column.
- We can use preview table to see the data. Right now it is empty, but we can insert One Row into ROOT_DEPTH table using insert statement below:
```
insert into root_depth 
values
(
    1,
    'S',
    'Shallow',
    'cm',
    30,
    45
);
```
- Sometimes, the Does not Exist or NOT authorized error will come up. It will happen due to role issues, ownership, etc, and can easily be fixed by changing the role, changing the context menus, or full qualify the object name by adding its full location.
- A Select star statement starts with SELECT * which means to ask for all columns in the table.
- If we want all columns, but not rows, we can just run a select * with a limit, like this.
```
SELECT *
FROM ROOT_DEPTH 
LIMIT 1;
```

### Worksheets & Warehouses
- Every worksheet has 4 context settings
- first 2 settings provide a shortcut to the database and warehouse.
- The other 2 context settings are for the user role and the warehouse. Warehouse is the computing power in snowflake.
- The warehouse in snowflake is called COMPUTE_WH. If 10 mins go by without running any code, it will turn off and saves cost. If code is ran, then it will turn on again
- ROLE and WAREHOUSE Drop menu values are REQUIRED
- DATABASE and SCHEMA drop menu values are suggested starting points but not required.
- Data in warehouses are metaphorical, where we place goods inside warehouses. The servers are the workers and data are the goods. Snowflake calls them storage and compute. Some warehouses are small, big, and more bigger warehouses has more computer power and servers.
- In the field of data warehousing, companies create Data Mart (like HR, Customer service, engineering).
- In Snowflake, data never sections off data because its architecture is designed for massive data retrieval and no need for replication.
- Every warehouse has access to all data at all times
- There are S, M, L and XL sizes of warehouses.
- We have different clusters for different sizes of warehouses (more clusters = bigger warehouses)
- Scaling up or down warehouses is changing the size of the warehouse.
- Elastic warehouses are called multi-cluster warehouses
- All snowflake editions offer scale up, scale down, auto-suspend, and auto-resume
- Changing the size of warehouse changes the number of servers in the cluster. (Scaling Up)
- Changing the size of an existing warehouse is called scaling up or scaling down
- If multi-cluster/elastic warehousing is available (Enterprise edition or above) a warehouse is capable of scaling out in times of increased demand.  (Adding temporary teams, made up of a collection of temporary workers).
- If multi-cluster scaling out takes place, clusters are added for the period of demand and then clusters are removed (snap back) when demand decreases. (Removing temporary teams).
- The number of servers in the original cluster dictates the number of servers in each cluster during periods where the warehouse scales out by adding clusters.
- You shouldn't always compute or upsize everything. Snowflake recommends always starting with extra-mall warehouses and only scale up if you find a good reason.
- XS warehouses cost less than five dollars to run for an hour. The biggest warehouse, the 6XL, costs ove 500 times that amount.
- Free trial has 400 credits, and you can run an XS for 400 hours, or run 6XL for less than one hour.
- For on the job snowflake usage, you will likely have people who oversee the configuration of your warehouses.
- Snowflake recommends that each account have people who oversee costs and will have advanced knowledge of how to best choose warehouse sizes and configure the elasticity settings.

### Snowflake Monitoring
- Snowflake has many ways for you to monitor and control costs.
- A resource monitor can help you monitor (now changed to cost management)
- When you get close to the daily limit, you will get a notification. If you want to work for a few more hours bump the limit up to 5 for the day. It's all within your power.
- 
  



