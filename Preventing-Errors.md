# How does a tangl prevent errors?

Let's start with classes defined in [README.md](https://github.com/mnbeer/Tangl#what-is-a-tangl), but without tangling PersonViewModel.PersonId to Person.PersonId.

```

    public class Person
    {
        public long PersonId { get; set; }
        public List<Address> Addresses { get; set; }
        
        // other properties here
    }

    class PersonViewModel
    {
        // Comment out the Tangl so it is not in use
        // [Tangl("Example.Domain.Person.PersonId")]
        public int PersonId { get; set; }
        public Address HomeAddress { get; set; }
    }
```

Now let's use AutoMapper to map the values of Person into PersonViewModel. Note the "THIS WILL FAIL" line.

```
       static void Main(string[] args)
        {
            var p = new Person();
            p.PersonId = Int64.MaxValue;

            var config = new MapperConfiguration(cfg => cfg.CreateMap<Person, PersonViewModel>());
            var mapper = new Mapper(config);
            // THIS WILL FAIL - A long can't be forced to an int
            PersonViewModel dto = mapper.Map<PersonViewModel>(p); 
        }
```
