Database manage system is a system software that allows user to create manage and retrieve information from the database, the sole purpose of this is to allow the user to manage the database. This acts as an interface between the user and the database.



Column/attribute/fields are the column of database
Records/tuple are the rows

object is the feature of databse that allows the user to perform different actions in the databse itself like retrieve datas, modify datas and so on.


Candidate keys those fields that can uniquely identify the records is called candidate keys. there can be multiple candidate keys..
Primary key the field which can uniquely identify a record and which cannot be NULL in value is called primary key. Primary key is selected from the candidate key. the best candidate key is choosent to be the primary key

Alternate key those candidate key which could be choosen as the priamry key but werent is called alternate key there can be multiple alternate keys


Advantage DBMS
better data integrity
good data backup and security
Faster than traditional databases
improved data sharingd
reduced data redundancy 


DDL commands are used to define modify or delete the structural object in table of database. For eg CREATE,DROP, ALTER.

DML commands are used to work with the datas stored in database tables. They let us modify insert or delete records. For eg INSERT, UPDATE, DELETE, SELECT


	INSERT INTO TABLENAME (COLUMN NAMES) VALUES (VALUES);
	CREATE TABLE NAME(
		FIELDS);
		DROP TABLE TABLENAME;
		RENAME  TABLENAME TO NEWTABLENAME
		DELETE FROM TABLENAME WHERE SMTH=SMTH;
		UPDATE TABLE SET FIELD=SADSD WHERE SMTH=SMTH;
		SELECT * FROM TABLE WHERE ........

dml required explicit commits or rollback 

DDL permanently changes once command is entered 


hierarchy model
one child only one parent its in tree like structure
it is simple to understand but it is not considered for complex relationships in databse

network model
one child multiple parent represented in graph like structures
it is more flexible
but still complex to design 

relational database
where datas are stored in forms of row and column where the columns are called attribute and rows are called records widely used model its easy flexible and can be used  to represent multiple relationships can be slower for very complex queries with multiple joins 

Entity relational database model 
where database is represented by entity attributes and relationships
it is widely represented in er diagram
it can be complex for all the user but it can be used to represent multiple relationships 



normalization is the process of organizing data to redundancy of data and improve data integrity


1NF the very first normalization the base of all table. the key features are
every values in this normalization are atomic 
dont have multiple values in same field


2NF
reduces partial dependencies by introducing primary key

features 
should be in 1nf 
every non key attribute must depend on whole primary key 
![[Pasted image 20260908161111.png]]


3NF 
msut be in2nf
notransitive dependencies
that means that every non key attribute must only depend on the primary key
![[Pasted image 20260908161534.png]]

centralized database
datas are stored in one single centralized location
user access the databse remotely or drectlyform central location
it is easier to manage and ismroe secure
single point of failure is the central device

Decentralizeddatabse
Datas are storedin multiple location
user canaccess from multiple locations
datas might be fragmented
improved relliabilityif onenode failsotherdoesnt fail
greater backup
bad security


data security is the measure taken to prevent unauthorizedaccess, data leaks, lossof data ,data theft ina database.It ensuredprivacy integratyand availability of a database 

Dataintegrity(making sure data are accurate and will nto cause future problems will notbiteyouinyour ass inthe future)
access control
data backup and recovery
data encryption