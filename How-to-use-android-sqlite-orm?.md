#Annotate POJO and put them under package alt.entity;
1. By default, android-sqlite-orm would retrieve and build database model according to classes under package alt.entity.*.   

2. Annotate POJO class with @Entity and  id field with @EntityId. Only valid POJO would be built into datamodel.  

  For example,
  
`      package alt.entity;`    
      `@Entity`    
      `public class Test {`    
          `@EntityId`    
          `public long id;`    
      `}`
  
#Use android-sqlite-orm
##Construct Database Model
3. pass android Context reference as argument to constructor of SQLiteDbConfiguration  
` SQLiteDbConfiguration db = new SQLiteDbConfiguration(this);`

##Open Connection to sqlite database
4. pass android Context reference as first argument and SQLiteDbConfiguration as second argument to  consturctor of SQLiteConnection(this,db);  
 `SQLiteConnection conn = new SQLiteConnection(this,db);  `
 `conn.Open();`

##Use SQLiteEntityCommand to handle operations
5. instance an object of Test  and call SQLiteEntityCommand methods to tackle CURD operations of test.  
` Test test = new Test();`  
 ###Insert record into sqlite database  
` Test afterInsertTest = new SQLiteEntityCommand<Test>(db.getDataBaseModel(),conn).insertEntity(test);`  
 ###Update  record into sqlite database  
` Test afterUpdateTest = new SQLiteEntityCommand<Test>(db.getDataBaseModel(),conn).updateEntity(test);`  
  