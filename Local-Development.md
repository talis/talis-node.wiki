Follow these steps to get a local development environment running:

#### Pre requisite

- install node and nvm

#### Step 1 - Checkout

```bash
git clone https://github.com/talis/talis-node.git
```

#### Step 1 - Install Dependencies

```bash
cd talis-node
nvm use
npm install
```

#### Step 3 - Bring up the redis as a service

```bash
 docker-compose up -d redis
```

#### Step 3 - Run the tests

```bash
# run unit tests
npm run unit-test
...

# run integration tests
npm run integration-test
```