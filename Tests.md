The unit and integration tests should be written for each class in the API code, except for the controllers. Controllers should be tested using end-to-end tests.

## Unit and integration tests

The main goal of a test is to check whenever a class or a function are actually doing what they suppose to do, or in other words meet the requirements described in a documentation, which can be for example JSDocs, Issue description or flow chart.

The tests should not test any implementation details and the black-box testing approach should be used.

Here is a good [video](https://www.youtube.com/watch?v=EZ05e7EMOLM&list=LL) explaining this testing methodology idea.


### Testing a behavior

As it was mentioned before, the test should be aware only of what a particular method does. Most of the API code is working directly or indirectly with DB, which makes it hard to write mocks for such classes. It is not only hard, but also takes a lot of time and makes tests be hard to read and harder to maintain, because mocks introduce a lot of additional code, which can be avoided by using an actual DB. Therefore there are created a setup for an in-memory database, which offers a balance between speed of the tests and their writing complexity. The setup also contains a mechanism of removing all data from the DB after each test (not test suite, but each `it()` statement), so you should not worry about it.

Here is a list of things to avoid or check during tests writing:

- You should not write any mocks, unless it is actually necessary. For example for some random number generators, timers, etc.
- In case you are not practicing TDD, you should try not to look at the implementation of a method, but write a test based on the JSDocs only. If you are not able to understand how to write a test based on information from a JSDocs, it can be a sign that the JSDocs should be improved, since their main purpose is to describe the usage and behavior of a method.
- Use test data builders and never couple the tests with code data classes, such as DTOs.
- When a method makes some changes to DB, you should not only check the method return value, but make a DB call (via ORM, not code method) to approve that the changes were made to the DB.


### Test data builders

The tests often need to use some data, for example for testing a clan creation, some clan data need to be used. In such cases the test data builder class must be used, which generates a data for such tests allowing however to override any value that you need. It is not only decrease test complexity, but decouples the test from the code. You can think of a situation, when there is a need to change a `CreateClanDto` class by adding a new property to it. In case all the `CreateClanDto` objects creations are hard coded, all of the tests where this object creation takes place, need to be changed. This is a test smell, that should be avoided. At the same time, if all data of this object is coming from one builder, then only its code need to be changed.

Test data builders should be placed to the same folder with according module to _data_ folder. For each data class required in tests one builder should be created. For all builders in the data folder a factory should be created with which these builders is easier to create in tests.


### Modules

When a class need to be created in Nest, typically some dependencies must be injected first and it is hard to create a class manually using `new` keyword. Therefore a _modules_ folder contains all necessary setup for classes creation.


### Test example

Below is an example of a test suite with exmplanations

```ts

// wrapper for a whole class under the test. Notice that it should contain the name of the class
describe('ClanService test suite', () => {
    // block with some common for whole test suite variables

    // The class that we test
    let clanService: ClanService;
    // Test data builder
    const clanBuilder = Factory.getBuilder('CreateClanDto');
    // some player data is often required for many methods to function, so one player with profile is precreated for each test suite
    const loggedPlayer = LoggedUser.getPlayer();
    // mongoose model for checking DB state
    const clanModel = ClanModule.getClanModel();

    // Create the ClanService instance, created here since the await has to be used and async functions are not allowed in the describe
    beforeAll(async () => {
        clanService = await ClanModule.getClanService(); 
    });

    // test suite for a method, notice that it should contain a name of the method
    // here all kinds of tests for the method should be placed
    // notice variable naming, it should be descriptive as in the code and help with reading the tests
    describe('createOne()', () => {
        // here we check that the method work as it suppose to and able to create the clan
        it('Should create a clan in DB, if valid params provided', async () => {
            // arrange part in the AAA, preparing all necessary setup
            const clanName = 'clan1';
            // since the name must be unique, we should override the value of it here just in case
            const clanToCreate = clanBuilder.setName(clanName).build();
    
            // act part of AAA, make the action
            const [result, errors] = await clanService.createOne(clanToCreate, loggedPlayer._id);
    
            // assert part of AAA, test what happen

            // Notice that we are making a query using the mongoose model, not some readOne() etc. of the ClanService
            const clanInDB = await clanModel.findOne({ name: clanName });
    
            expect(errors).toBeNull();
            expect(result).toEqual(expect.objectContaining({...clanToCreate, _id: expect.any(ObjectId)}));
            expect(result).toEqual(expect.objectContaining({ ...clanInDB.toObject() }));
        });
    });
});
```
