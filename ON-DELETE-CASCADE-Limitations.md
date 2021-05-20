**Original source**: https://docs.microsoft.com/en-us/ef/core/saving/cascade-delete#database-cascade-limitations

Some databases, most notably SQL Server, have limitations on the cascade behaviors that form cycles. For example, consider the following model:

    public class Blog 
    {
        public int Id { get; set; }
        public string Name { get; set; }

        public IList<Post> Posts { get; } = new List<Post>();

        public int OwnerId { get; set; }
        public Person Owner { get; set; }
    }

    public class Post 
    {
        public int Id { get; set; }
        public string Title { get; set; }
        public string Content { get; set; }

        public int BlogId { get; set; }
        public Blog Blog { get; set; }

        public int AuthorId { get; set; }
        public Person Author { get; set; }
    }

    public class Person
    {
        public int Id { get; set; }
        public string Name { get; set; }

        public IList<Post> Posts { get; } = new List<Post>();

        public Blog OwnedBlog { get; set; }
    }

This model has three relationships, all required and therefore configured to cascade delete by convention:
 - Deleting a blog will cascade delete all the related posts
 - Deleting the author of posts will cause the authors' posts to be cascade deleted
 - Deleting the owner of a blog will cause the blog to be cascade deleted

This is all reasonable (if a bit draconian in blog management policies!) but attempting to create a SQL Server database with these cascades configured results in the following exception:

***

**Microsoft.Data.SqlClient.SqlException (0x80131904): Introducing FOREIGN KEY constraint 'FK_Posts_Person_AuthorId' on table 'Posts' may cause cycles or multiple cascade paths. Specify ON DELETE NO ACTION or ON UPDATE NO ACTION, or modify other FOREIGN KEY constraints.**
***


There are two ways to handle this situation:

1) Change one or more of the relationships to not cascade delete. Set nullable foreign key property:
`public int? BlogId { get; set; }`
But this is possible if the entity can logically exist without relational property!

2) Configure the database without one or more of these cascade deletes, then **ensure all dependent entities are loaded so that EF Core can perform the cascading behavior**.

_Remark:_
_EF Core always applies configured cascading behaviors to tracked entities. This means that **if the application loads all relevant dependent/child entities into the DbContext**, then cascading behaviors will be correctly applied regardless of **how the database is configured**._

_BUT: If we know that the **database is configured with Cascade deletion**, then we can delete a blog without first loading posts, and **the database will take care of deleting all** the posts that were related to that blog_

So we can keep the blog-owner relationship required and configured for cascade delete, but make this configuration only apply to tracked entities, not the database:

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder
            .Entity<Blog>()
            .HasOne(e => e.Owner)
            .WithOne(e => e.OwnedBlog)
            .OnDelete(DeleteBehavior.ClientCascade);
    }

Basically, a 'migration' is necessary when you want to update the database to be compatible with your new/changed code.

OnModelCreating is necessary when you have to tell EF how the entities map to a database. You shouldn't confuse the two things.

So in the method `OnModelCreating` we set our Behavior for EF Core, and in Migrations, we set `ReferentialAction` - how our Database is configured.

***

If we somehow forget to load including entities to DbContext and delete the relational entity, this would result in an exception _if the foreign key constraint in the database is not configured for cascade deletes_. So we need to analyze which property to set NO ACTION, which relational entities are more likely to be deleted.

![Cascade](https://user-images.githubusercontent.com/59091855/118833193-f0a1b980-b8c9-11eb-9952-31c726adf936.png)



***
In EF Core ReferentialAction.Restrict option is used for deletes, which is translated to ON DELETE NO ACTION for SQL Server.
 Source: https://www.learnentityframeworkcore.com/conventions/one-to-many-relationship

**Note** that some database engines do not support or correctly honor every ReferentialAction.
  Documentation: https://docs.microsoft.com/en-us/dotnet/api/microsoft.entityframeworkcore.migrations.referentialaction?view=efcore-5.0
So referential action is better to choose as it's named in DBMS.
