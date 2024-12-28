# Overview

Tried to simulate the use-case we will have - single business entity (Person) that has Contacts.

Each entity had a _million_ rows in corresponding table (__5M__ rows in total for each approach).

During insert benchmark the database size grew with each workload execution, and by the final run there were __10M__ rows total, therefore for consistency after each type of benchmark (insert, update, search) the database was completely reset to initial __5M__ rows.

# Separate entities
## Entity Configuration

> [!NOTE]
> Entities are not included, as everything is in configuration

```csharp
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<PersonSeparate>(entity =>
        {
            entity.ToTable("Persons_Separate");
            entity.HasKey(p => p.Id);
            
            entity.HasOne(p => p.Contact)
                .WithOne()
                .HasForeignKey<PersonSeparate>(p => p.ContactSeparateId);
        });
        
        modelBuilder.Entity<ContactSeparate>(entity =>
        {
            entity.ToTable("Contacts_Separate");
            entity.HasKey(e => e.Id);

            entity.HasMany(e => e.Addresses)
                  .WithOne(a => a.Contact)
                  .HasForeignKey(a => a.ContactSeparateId)
                  .OnDelete(DeleteBehavior.Cascade);

            entity.HasMany(e => e.Phones)
                  .WithOne(a => a.Contact)
                  .HasForeignKey(a => a.ContactSeparateId)
                  .OnDelete(DeleteBehavior.Cascade);

            entity.HasMany(e => e.Emails)
                  .WithOne(a => a.Contact)
                  .HasForeignKey(a => a.ContactSeparateId)
                  .OnDelete(DeleteBehavior.Cascade);
        });

        modelBuilder.Entity<AddressSeparate>(entity =>
        {
            entity.ToTable("Addresses_Separate");
            entity.HasKey(e => e.Id);
        });

        modelBuilder.Entity<PhoneSeparate>(entity =>
        {
            entity.ToTable("Phones_Separate");
            entity.HasKey(e => e.Id);
        });

        modelBuilder.Entity<EmailSeparate>(entity =>
        {
            entity.ToTable("Emails_Separate");
            entity.HasKey(e => e.Id);

            // Index on Email for faster searching
            entity.HasIndex(e => e.Address);
        });
    }
```

## Benchmarks
The following benchmarks were run:

> [!NOTE]
> `BatchSize = 10_000`

```csharp
    [Benchmark]
    public void Insert_Separate()
    {
        using var ctx = new SeparateEntitiesDbContext(ConnectionString);
        var newPeople = DataGenerator.GenerateSeparateContacts(BatchSize);

        ctx.People.AddRange(newPeople);
        ctx.SaveChanges();
    }

    [Benchmark]
    public void Update_Separate()
    {
        using var ctx = new SeparateEntitiesDbContext(ConnectionString);

        // Just take a small sample for demonstration
        var people = ctx.People
            .Include(p => p.Contact)
            .ThenInclude(c => c.Addresses)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Emails)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Phones)
            .Take(1000)
            .ToList();

        foreach (var p in people)
        {
            p.FirstName += "_Updated";
            if (p.Contact.Phones.Count != 0)
                p.Contact.Phones[0].Number = "UPDATED-" + p.Contact.Phones[0].Number;
        }

        ctx.SaveChanges();
    }

    [Benchmark]
    public void SearchByEmailSingle_Separate()
    {
        using var ctx = new SeparateEntitiesDbContext(ConnectionString);

        // We can go directly to Emails table and join contacts, but it will then require a second query to get to person
        // var matches = ctx.Emails
        //     .Where(e => e.Address == TestEmail)
        //     .Include(e => e.Contact)
        //     .ToList();
        var people = ctx.People
            .FirstOrDefault(p => p.Contact.Phones.Any(ph => ph.Number == TestEmail));
    }

    [Benchmark]
    public void SearchByPhoneSingle_Separate()
    {
        using var ctx = new SeparateEntitiesDbContext(ConnectionString);

        var person = ctx.People
            .FirstOrDefault(p => p.Contact.Phones.Any(ph => ph.Number == TestPhone));
    }
    
    [Benchmark]
    public void SearchByEmailSubstring_Separate()
    {
        using var ctx = new SeparateEntitiesDbContext(ConnectionString);

        var people = ctx.People
            .Where(p => p.Contact.Emails.Any(e => e.Address.Contains(TestEmail)))
            .ToList();
    }

    [Benchmark]
    public void SearchByPhoneSubstring_Separate()
    {
        using var ctx = new SeparateEntitiesDbContext(ConnectionString);

        var people = ctx.People
            .Where(p => p.Contact.Phones.Any(ph => ph.Number.Contains(TestPhone)))
            .ToList();
    }
```

## Benchmarks results

| Method                          | Mean        | Error     | StdDev      | Median      | Gen0        | Gen1       | Gen2      | Allocated    |
|-------------------------------- |------------:|----------:|------------:|------------:|------------:|-----------:|----------:|-------------:|
| Insert_Separate                 | 27,916.4 ms | 653.11 ms | 1,894.78 ms | 27,774.9 ms | 131000.0000 | 37000.0000 | 4000.0000 | 815222.16 KB |
| Update_Separate                 |  1,458.1 ms | 111.39 ms |   324.94 ms |  1,383.1 ms |   5000.0000 |  2000.0000 |         - |  32840.89 KB |
| SearchByEmailSingle_Separate    |    494.2 ms |   3.19 ms |     2.49 ms |    494.3 ms |           - |          - |         - |    133.54 KB |
| SearchByPhoneSingle_Separate    |    558.0 ms |  16.12 ms |    47.52 ms |    593.3 ms |           - |          - |         - |    133.49 KB |
| SearchByEmailSubstring_Separate |    486.5 ms |   9.66 ms |    21.20 ms |    493.0 ms |           - |          - |         - |    133.84 KB |
| SearchByPhoneSubstring_Separate |    692.8 ms |  13.60 ms |    15.12 ms |    698.1 ms |           - |          - |         - |    133.88 KB |

# Owned entities
## Entity Configuration

> [!NOTE]
> Entities are not included, as everything is in configuration

```csharp
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<PersonOwned>(person =>
        {
            person.ToTable("Persons_Owned");
            person.HasKey(p => p.Id);

            person.OwnsOne(p => p.Contact, contact =>
            {
                contact.ToTable("Contacts_Owned");
                contact.WithOwner().HasForeignKey("PersonOwnedId");
                contact.Property<long>("Id");
                contact.HasKey("Id");

                // Addresses
                contact.OwnsMany(c => c.Addresses, a =>
                {
                    a.ToTable("Addresses_Owned");
                    a.WithOwner().HasForeignKey("ContactOwnedId");
                    a.Property<long>("Id"); // shadow key
                    a.HasKey("Id");
                });

                // Phones
                contact.OwnsMany(c => c.Phones, p =>
                {
                    p.ToTable("Phones_Owned");
                    p.WithOwner().HasForeignKey("ContactOwnedId");
                    p.Property<long>("Id");
                    p.HasKey("Id");
                });

                // Emails
                contact.OwnsMany(c => c.Emails, e =>
                {
                    e.ToTable("Emails_Owned");
                    e.WithOwner().HasForeignKey("ContactOwnedId");
                    e.Property<long>("Id");
                    e.HasKey("Id");
                    e.HasIndex("Address"); // Owned indexes are possible
                });
            });
        });
    }
```

## Benchmarks
The similar benchmarks were run:

> [!NOTE]
> `BatchSize = 10_000`

```csharp
    [Benchmark]
    public void Insert_Owned()
    {
        using var ctx = new OwnedEntitiesDbContext(ConnectionString);
        var newPeople = DataGenerator.GenerateOwnedContacts(BatchSize);

        ctx.People.AddRange(newPeople);
        ctx.SaveChanges();
    }

    [Benchmark]
    public void Update_Owned()
    {
        using var ctx = new OwnedEntitiesDbContext(ConnectionString);

        var people = ctx.People
            .Include(p => p.Contact)
            .ThenInclude(c => c.Addresses)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Emails)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Phones)
            .Take(1000)
            .ToList();

        foreach (var p in people)
        {
            p.FirstName += "_Updated";
            if (p.Contact.Phones.Count != 0)
                p.Contact.Phones[0].Number = "UPDATED-" + p.Contact.Phones[0].Number;
        }

        ctx.SaveChanges();
    }

    [Benchmark]
    public void SearchByEmailSingle_Owned()
    {
        using var ctx = new OwnedEntitiesDbContext(ConnectionString);

        var person = ctx.People
            .FirstOrDefault(p => p.Contact.Phones.Any(ph => ph.Number == TestEmail));
    }

    [Benchmark]
    public void SearchByPhoneSingle_Owned()
    {
        using var ctx = new OwnedEntitiesDbContext(ConnectionString);

        var person = ctx.People
            .FirstOrDefault(p => p.Contact.Phones.Any(ph => ph.Number == TestPhone));
    }

    [Benchmark]
    public void SearchByEmailSubstring_Owned()
    {
        using var ctx = new OwnedEntitiesDbContext(ConnectionString);

        var people = ctx.People
            .Where(p => p.Contact.Emails.Any(e => e.Address.Contains(TestEmail)))
            .ToList();
    }

    [Benchmark]
    public void SearchByPhoneSubstring_Owned()
    {
        using var ctx = new OwnedEntitiesDbContext(ConnectionString);

        var people = ctx.People
            .Where(p => p.Contact.Phones.Any(ph => ph.Number.Contains(TestPhone)))
            .ToList();
    }
```

## Benchmarks results

| Method                       | Mean        | Error     | StdDev    | Gen0        | Gen1       | Gen2      | Allocated   |
|----------------------------- |------------:|----------:|----------:|------------:|-----------:|----------:|------------:|
| Insert_Owned                 | 24,734.2 ms | 481.83 ms | 626.51 ms | 131000.0000 | 38000.0000 | 4000.0000 | 814854.8 KB |
| Update_Owned                 |  1,439.3 ms |  104.2 ms |  307.2 ms |   6000.0000 |  3000.0000 | 1000.0000 | 31544.94 KB |
| SearchByEmailSingle_Owned    |    496.6 ms |   9.90 ms |   8.27 ms |           - |          - |         - |   138.49 KB |
| SearchByPhoneSingle_Owned    |    499.5 ms |   9.94 ms |  20.31 ms |           - |          - |         - |   138.37 KB |
| SearchByEmailSubstring_Owned |    574.2 ms |  13.76 ms |  40.14 ms |           - |          - |         - |   136.77 KB |
| SearchByPhoneSubstring_Owned |    690.3 ms |  13.58 ms |  24.49 ms |           - |          - |         - |   136.08 KB |


# Summary

Separate entities can be used without the business entity (person in this example), e.g., we can query or modify them without queriyng Person or any other business entity table. They can provide more flexibility, but require more custom logic.

Owned entities provide less flexibility because they can't be managed outside of the business entity scope, but in general this is what we need by requirement, and they require a bit less custom logic at first glance.

# Additional benchmarks
## Separate entities update with split query.
### Benchmark

```csharp
    [Benchmark]
    public void Update_Separate()
    {
        using var ctx = new SeparateEntitiesDbContext(ConnectionString);

        // Just take a small sample for demonstration
        var people = ctx.People
            .Include(p => p.Contact)
            .ThenInclude(c => c.Addresses)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Emails)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Phones)
            .Take(1000)
            .AsSplitQuery()
            .ToList();

        foreach (var p in people)
        {
            p.FirstName += "_Updated";
            if (p.Contact.Phones.Count != 0)
                p.Contact.Phones[0].Number = "UPDATED-" + p.Contact.Phones[0].Number;
        }

        ctx.SaveChanges();
    }
```

### Results

| Method          | Mean    | Error    | StdDev   | Gen0      | Gen1      | Gen2      | Allocated |
|---------------- |--------:|---------:|---------:|----------:|----------:|----------:|----------:|
| Update_Separate | 1.354 s | 0.0536 s | 0.1546 s | 6000.0000 | 3000.0000 | 1000.0000 |   30.9 MB |

## Owned entities update with split query.
### Benchmark

```csharp
    [Benchmark]
    public void Update_Owned()
    {
        using var ctx = new OwnedEntitiesDbContext(ConnectionString);
    
        var people = ctx.People
            .Include(p => p.Contact)
            .ThenInclude(c => c.Addresses)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Emails)
            .Include(p => p.Contact)
            .ThenInclude(c => c.Phones)
            .Take(1000)
            .AsSplitQuery()
            .ToList();
    
        foreach (var p in people)
        {
            p.FirstName += "_Updated";
            if (p.Contact.Phones.Count != 0)
                p.Contact.Phones[0].Number = "UPDATED-" + p.Contact.Phones[0].Number;
        }
    
        ctx.SaveChanges();
    }
```

### Results

| Method       | Mean    | Error    | StdDev   | Gen0      | Gen1      | Gen2      | Allocated |
|------------- |--------:|---------:|---------:|----------:|----------:|----------:|----------:|
| Update_Owned | 5.225 s | 0.1007 s | 0.1160 s | 5000.0000 | 2000.0000 | 1000.0000 |  25.72 MB |