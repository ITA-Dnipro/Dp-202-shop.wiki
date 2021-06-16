### How to set up server locally

***

1. Clone [repository](https://github.com/ITA-Dnipro/Dp-202-shop)
2. Run `npm install`
3. Create database using PostgreSQL
4. Create .env file like .env.example
5. Make migrations from folder 'db' using command `npx sequelize-cli db:migrate`
6. Make seeds from folder 'db' using command `npx sequelize-cli db:seed:all`
7. Run `npm star`
8. Server run on the port which you enter in .env file
