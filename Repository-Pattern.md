# Concerning ORMs and Repositories

"The architecture should be independent of the frameworks"
    -Robert "Uncle Bob" C. Martin

There is quite a large amount of controversy regarding the implementation of the repository and unit of work patterns in the industry.

Some arguments are that the repository should expose the unit of work as to inject only the repository that you need in a given class.
This is a sound argument if you have a large schema that has no grouping and you need to keep things practical.
The drawback however is that you need to inject the context in a given repository and you have to keep it a singleton manually.

If however you can group your repositories in some logical way like when you are following a domain driven approach and you can create a few contexts instead of just one, then this implementation that I shpwcase in this project is a great solution. You only need to inject your unit of work and you don't have any worries around duplicated contexts or detached entities. Have a look at the ApplicationUserController. There are comments explaining the pattern as you follow the code. I will elaborate in future.

If you are implementing IQueryable on your entities however, then you are doing it wrong.

### Entity Framework As an ORM and the Repository pattern



This particular implementation is what I've found to work really well.