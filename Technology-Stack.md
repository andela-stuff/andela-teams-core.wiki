Several technologies are represented in this project. This document outlines the most significant ones.

To see how this project integrates with third party APIs checkout [Third Party Integrations](Third-Party-Integrations).

## Server

This project is built on [Node](https://nodejs.org/), using [Express](https://expressjs.com/) as the server and [Sequelize](http://docs.sequelizejs.com/) as the ORM for communicating with the [Postgres DB](https://www.postgresql.org/).

## Authentication and Code Base Organization

Written in ES6+, [babel](https://babeljs.io/) is used for transpiling down to ES5.

[JWT](https://jwt.io/) is used for authentication. The package [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken) is utilized.

## Style Checking and Best Practices

This project Uses [eslint](https://eslint.org/) which was configured to use [Airbnb-base](https://www.npmjs.com/package/eslint-config-airbnb-base) rules for style checking.

## Testing

This project uses [Mocha](https://mochajs.org/), [Chai](http://chaijs.com/) and [Chai-Http](http://chaijs.com/plugins/chai-http/) for testing.

## Resources

> * [Getting Started with Node, Express and Postgres Using Sequelize](https://scotch.io/tutorials/getting-started-with-node-express-and-postgres-using-sequelize)

> * [Chai](http://chaijs.com/)
> * [Chai BDD](http://chaijs.com/api/bdd/)

## Postgres
> * [Postgres Guide](http://postgresguide.com/)
> * [Postgres Tutorial](http://www.postgresqltutorial.com/)  
> * [Getting Started with PostgreSQL on Mac OSX](https://www.codementor.io/engineerapart/getting-started-with-postgresql-on-mac-osx-are8jcopb)
> * [psql error](https://stackoverflow.com/questions/17633422/psql-fatal-database-user-does-not-exist)
> * how to enter the psql terminal: `psql -d template1`

## Sequelize
> [Sequelize](http://docs.sequelizejs.com/manual/index.html)

## Swagger
> [swagger-jsdoc](https://github.com/Surnet/swagger-jsdoc/blob/HEAD/docs/GETTING-STARTED.md)
