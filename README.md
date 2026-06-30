# Assignment II: Oracle Pluggable Database (PDB) Administration

## 1. Assignment Overview
This assignment demonstrates the practical configuration and administration of Oracle Multitenant Architecture. It covers provisioning a custom Pluggable Database (PDB), user schema management, and managing temporary database lifecycles.

## 2. Oracle Environment
- **Oracle Database Version:** Oracle Database 21c Express Edition (XE)
- **Operating System:** Windows 10 / 11
- **Tools Used:** SQL*Plus via Windows Command Prompt

## 3. Task Documentation

### Task 1: PDB Creation and User Configuration
- **PDB Name:** rw_pdb_31742
- **Configured Username:** Edmond_plsqlauca_31742

![PDB Creation](./screenshots/pdb_creation.png)
![User Creation](./screenshots/user_creation.png)
![User Login Connection](./screenshots/user_login.png)

### Task 2: Temporary PDB Lifecycle Management
A secondary staging PDB (`rw_to_delete_pdb_31742`) was safely brought online, checked via system data dictionary views, taken offline, and permanently purged from the storage array to clear the local disk space footprint.

![Temporary PDB Provisioning](./screenshots/temporary_pdb_creation.png)
![Temporary PDB Dropped](./screenshots/temporary_pdb_deletion.png)

## 4. Challenges and Solutions
- **Challenge 1:** Encountered an explicit `ORA-65005` error path-matching issue on Windows when trying to use default folder conversions with Unix forward-slash elements.
- **Solution 1:** Bypassed string path replacements by using the unified native command parameter `CREATE_FILE_DEST = 'C:\APP\USER\PRODUCT\21C\ORADATA\XE\';`.
- **Challenge 2:** Experienced a connection management listener block (`ORA-12541: TNS:no listener`) when using network paths locally.
- **Solution 2:** Resolved by passing local environment credentials safely with elevated session tracking parameters using `CONNECT Edmond_plsqlauca_31742/Password123 AS SYSDBA;`.
- **Challenge 3:** Local host proxy settings blocked visual display renders for port 5500 (`ERR_CONNECTION_REFUSED`).
- **Solution 3:** Bypassed the visual page by running a direct database terminal validation check (`SELECT dbms_xdb_config.gethttpsport() FROM dual;`) which verified the underlying port listener configurations were structurally mapped to port 5500.

## 5. Lessons Learned
- Developed a comprehensive understanding of Container vs. Pluggable database layers.
- Mastered structural target storage directory mapping commands using parameter destinations on Windows environments.
- Learned safe data purging methods using isolation parameters like `INCLUDING DATAFILES`.

## 6. Integrity Statement
I confirm that this assignment represents my own practical work, screenshots, and documentation. All external resources consulted have been properly acknowledged.
