# Concerning ORMs and Repositories

"The architecture should be independent of the frameworks"
    -Robert "Uncle Bob" C. Martin

Many developers avoid applying these patterns for the reason that it is a laborious exercise and that the persistance layer rarely gets swapped out during the lifetime of a system.

BUT IT DOES HAPPEN...

But of even greater importance is the decoupling you achieve.

Dependency Injection and Inversion of Control has become the standard by which you will be measured and for good reason.
It allows for test driven development and mocking of data for which there are just countless benefits.

In the Agile methodology the aim is to get ideas to your market/customers as soon as possible and to gauge the response. If the market does not like the idea then you can adapt quickly before major resources a put into the feature. This was not the case until recently and many projects has failed as a consequence.

These days you can even use a NoSQL approach to speed up show casing and it is all thanks to dependency injection and inversion of control. Combined with generics and JSON objects development timelines have been greatly reduced.

It only takes some time initially to setup the pattern and you will thank yourself greatly further along the development process.

That being said, do not over engineer your patterns or use a pattern for the sake of it. Use it where you need to only.

Also keep your code simple to read for other developers in your team. I can not stress this enough. Nothing is as frustrating as having to figure out what the hell a previous developer did if the code is not easy to follow. You think you might be very smart but in reality you are being selfish and nobody appreciates it. Six months older you will feel exactly the same way I promise you. You should write your code as if you are thinking of the guy who will one day take over from you.

But let uncle Bob explain it to you: [Clean Code - Uncle Bob](https://www.youtube.com/watch?v=7EmboKQH8lM&list=PL5VuvCwewWmNJUD30MJw6h7twhPwYCs7x&index=20&t=5259s)

There is quite a large amount of controversy regarding the implementation of the repository and unit of work patterns in the industry.

Some arguments are that the repository should expose the unit of work as to inject only the repository that you need in a given class.
This is a sound argument if you have a large schema that has no grouping and you need to keep things practical.
The drawback however is that you need to inject the context in a given repository and you have to keep it a singleton manually.

If however you can group your repositories in some logical way like when you are following a domain driven approach and you can create a few contexts instead of just one, then this implementation that I shpwcase in this project is a great solution. You only need to inject your unit of work and you don't have any worries around duplicated contexts or detached entities. Have a look at the ApplicationUserController. There are comments explaining the pattern as you follow the code. I will elaborate in future.

If you are implementing IQueryable on your entities however, then you are doing it wrong.

## Entity Framework As an ORM and the Repository pattern

Some would argue that Entity Framework is an implementation of the repository pattern and the unit of work pattern and they are not wrong. But they are not right either, As a quick and dirty this does apply and you can get pretty decent results using it as is.

Entity Framework/Core allows for migrations and seeding which is an absolute blessing if you've come from the days of ADO.NET.
It is however still bulky and slow(er).

Entity Framework can also be fussy around how certain types are mapped. If you have used DataAnnotations and Fluent mapping you will know that you sometimes get illogical exceptions.

Beware the circular reference when using Newtonsoft Json.

An ORM will never beat stored procedures and it is not in your best interests to only ever use an ORM.

## NHibernate and ADO.NET As an ORM and the Repository pattern

There is still much to be said in in favor of NHibernate and ADO.NET