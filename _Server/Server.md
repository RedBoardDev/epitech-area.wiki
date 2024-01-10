The server is the core of the HarmonieWeb project. It is the part that will be installed on the server of the association. It is composed of a REST API and it communicates with the web and mobile clients through HTTP requests.

The server manages all user datas and the different services available on the platform by storing them in a database. It also manages the authentication of the users.

It is written in NodeJS with the Express framework. It uses a MariaDB (MySQL) database to store the datas.

## Services

The server provides different services to the clients. Here is a list of the services currently available:

- [[Discord]]
- [[Github]]
- [[ Microsoft calendar | Microsoft-calendar ]]
- [[Notion]]
- [[Twitch]]
- [[Youtube]]
- [[Spotify]]

This server manages everything related to the services. It tells the clients what are the services that are available and what are all the informations about them. It also manages the user's authentication with each service and stores the credentials and tokens. Finally, it manages the triggers and actions of the services by checking every 10 seconds if a trigger is triggered and by executing the actions when a trigger is triggered. You can find an explnation of the service manager in the [[ServiceManager]] page.

## Usage

### Installation

To install the server, you need to have NodeJS and MariaDB installed on your server.

First, clone the repository on your server:

```bash
git clone https://github.com/RedBoardDev/epitech-area.git
cd epitech-area/server
```

Then, install the dependencies:

```bash
npm i
```

Finally, you need to create a `.env` file at the root of the server directory. This file will contain the environment variables needed to run the server.

```bash
cp .env_example .env
```

You can now edit the `.env` file to set the environment variables.

### Run

To run the server, you just need to run the following command:

```bash
npm start
```

### Docker

You can also run the server with Docker. To do so, you need to have Docker and Docker Compose installed on your server.

There are two Dockerfiles available: one for the database and one for the server.

## API documentation

The API documentation is available when the server is running at the `/docs` endpoint.

You can access it now at [here](https://area.mazettt.fr/api/docs)
