We are using Supertest combined with Jest to test the functionality of our routes, with MongoMemoryServer as a mock MongoDB service that runs in RAM during the testing process.

A guide to how we set up Supertest can be found [here](https://zellwk.com/blog/endpoint-testing/), and the guide to how the memory server was set up for testing is [here](https://dev.to/paulasantamaria/testing-node-js-mongoose-with-an-in-memory-database-32np).

An example of how this looks for a POST request in practice is below:

    it('Empty post request leads to the following errors', async () => {
      const createAuthEmptyUser = await request.post('/api/auth');
      let errors = createAuthEmptyUser.body.errors.map((e) => e.msg);
      expect(errors.length).toEqual(2)
      expect(errors).toContain('Please include a valid email')
      expect(errors).toContain('Password is required')
    });