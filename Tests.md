The unit and integration tests should be written for each class in the API code, except for the controllers. Controllers should be tested using end-to-end tests.

## Unit and Integration Tests

The main goal of a test is to check whether a class or function is actually doing what it's supposed to do—in other words, to ensure it meets the requirements described in the documentation, which could be in formats like JSDocs, issue descriptions, or flowcharts.

Tests should not verify implementation details, and the black-box testing approach should be used.

Here is a helpful [video](https://www.youtube.com/watch?v=EZ05e7EMOLM&list=LL) explaining this testing methodology.

### Testing Behavior

As mentioned earlier, tests should focus only on what a particular method does. Most of the API code works directly or indirectly with the database (DB), making it difficult to create mocks for such classes. Not only is it challenging, but it also takes a lot of time and makes tests harder to read and maintain, as mocks introduce additional code that can often be avoided by using an actual DB.

To address this, an in-memory database setup is provided, offering a balance between the speed of tests and the complexity of writing them. The setup also includes a mechanism to clear all data from the DB after each test (not the test suite, but each it() statement), so you don’t need to worry about data persistence.

Here are some guidelines to follow while writing tests:

- Avoid writing mocks unless absolutely necessary (e.g., for random number generators, timers, etc.).
- If you are not practicing TDD, try not to reference the method’s implementation while writing tests. Instead, base your tests on the JSDocs. If you find it difficult to write a test using only the JSDocs, it could be a sign that the documentation needs improvement since its primary purpose is to describe the usage and behavior of a method.
- Use test data builders and avoid coupling your tests with code data classes like DTOs.
- When a method modifies the DB, don’t just check the return value of the method. Also, make a DB call (via ORM, not the code method) to verify that the changes were successfully made in the DB.

### Test Data Builders

Tests often need to work with data. For example, when testing clan creation, you’ll need some clan data. In such cases, a test data builder class should be used. This class generates data for tests while allowing you to override any values as needed. This approach reduces test complexity and decouples the test from the code.

Consider a scenario where the `CreateClanDto` class is modified by adding a new property. If the creation of `CreateClanDto` objects is hard-coded in the tests, every instance where this object is created will need to be updated. This is a test smell that should be avoided. However, if all the object data comes from a single builder, only the builder code needs to be updated.

Test data builders should be placed in the _data _ folder within the same directory as the corresponding module. For each data class required in the tests, a builder should be created. Additionally, a factory should be created for all builders in the _data _ folder to simplify their use in tests.
Modules

When creating a class in Nest, some dependencies usually need to be injected first, making it difficult to manually instantiate the class using the `new` keyword. The modules folder contains all the necessary setup for creating classes.


### Test example

Below is an example of a test suite with explanations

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
