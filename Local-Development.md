## Configure Local Development Using Docker

Follow these steps to get a local development environment running:

#### Step 1 - Build the Docker image

```bash
git clone https://github.com/talis/talis-node.git
cd talis-node
docker build -t talis/talis-node .
```

#### Step 2 - Bring up the redis as a service

```bash
 docker-compose up -d redis
```

#### Step 3 - Run the development container

```bash
docker-compose run --rm talis_node_dev

# then inside the running container

```bash
# run npm install
root@bcafb397795e:/var/talis-node# npm install
...

# run unit tests
root@bcafb397795e:/var/talis-node# npm run unit-test
...

# run integration tests
root@bcafb397795e:/var/talis-node# npm run integration-test
```