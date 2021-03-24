The idea of this process is basically this: the database and the developer's local model snapshot are not in the same state, so we are going to apply the current snapshot from the "develop" branch, and then add migrations which you have created locally over it.

Here is the solution how to do it properly: 
- remove the `_MigrationHistory` table from the database

- remove individual migration files in your project's "Migrations" folder

- open the Package Manager Console;

- type `Add-Migration <migration_name>`;

- open up the newly created migration file; 

- there can be 2 possible case scenario: 

  1. if `Up()` and `Down()` methods are not empty, comment out that code, or just put a `return` at the top of the code like it is shown below, and run 
  `Update-Database` (this case happens when model state have been changed, but not applied to the local database).
```dotnet
protected override void Up(MigrationBuilder migrationBuilder)
        {
            return;
            
            migrationBuilder.AddForeignKey(
                name: "FK_Table1_Table2_Id",
                table: "Table1");
        }
```
                         _**OR**_
```dotnet
protected override void Up(MigrationBuilder migrationBuilder)
        {
         // migrationBuilder.AddForeignKey(
             // name: "FK_Table1_Table2_Id",
             // table: "Table1");
        }
```
  Then type `Add-Migration <migration_name>` command again. It will create a new migration file with empty `Up()` and `Down()` methods. 

  At this moment be especially careful: **open previous migrations file, copy commented out code from `Up()` and paste it into the last migration `Up()` 
  method. Do the same with the `Down()` method.** 
  
  2. if `Up()` and `Down()` methods are empty, then you can just run `Update-Database`. 
  Although `Up()` does nothing, it still yet writes the migration record into the database and thus applies model snapshot from the "develop" branch.

After that, global and your local shapshots will be in sync, and new migrations can be created in the same way as always.