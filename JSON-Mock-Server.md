### How to set up server locally

***

1. Clone [repository](https://github.com/ITA-Dnipro/Dp-202-shop)
2. Run `npm install`
3. Create a database using PostgreSQL
4. Create .env file like in .env.example
5. Make migrations from folder 'db' using a command `npx sequelize-cli db:migrate`
6. Make seeds from folder 'db' using a command `npx sequelize-cli db:seed:all`
7. Run `npm start`
8. Server runs on the port which you entered in .env file
