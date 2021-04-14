In the `bcdhub` folder,

```sh
sudo mkdir -p db mqdata esdata
sudo chmod 777 -R db
sudo chmod 777 -R esdata

# Do not chmod for rabbitmq
```

```sh
docker-compose -f docker-compose.yml build
docker-compose -f docker-compose.yml up
docker-compose -f docker-compose.yml down
```

Setup an `.env` file following `readme.md`
```
BCD_ENV=development
COMPOSE_PROJECT_NAME=bcd-dev
GIN_MODE=debug
ES_JAVA_OPTS=-Xms1g -Xmx1g
POSTGRES_USER=root
POSTGRES_PASSWORD=root
POSTGRES_DB=bcd
RABBITMQ_DEFAULT_USER=guest
RABBITMQ_DEFAULT_PASS=guest
ES_REQUESTS_PORT=9200
RABBITMQ_PORT=5672
POSTGRES_PORT=5432
```

## Building indexer
```sh
cd cmd/indexer
go mod download
go build -a -installsuffix cgo -o ./bin/indexer
```

## Run indexer from command line
cd cmd/indexer
```
BCD_ENV=development COMPOSE_PROJECT_NAME=bcd-dev GIN_MODE=debug POSTGRES_USER=root POSTGRES_PASSWORD=root POSTGRES_DB=bcd RABBITMQ_DEFAULT_USER=guest RABBITMQ_DEFAULT_PASS=guest ES_REQUESTS_PORT=9200 RABBITMQ_PORT=5672 POSTGRES_PORT=5432 SHARE_PATH=./bcdshare ./bin/indexer
```