# /backend/config/index.js

```
import session from 'express-session';
import expressMySqlSession from 'express-mysql-session';

const MySQLStore = expressMySqlSession(session);

const config = {
  db: {
    host: 'your db server host address',
    user: 'mysql user name',
    password: 'mysql password',
    port: 3306,
    database: 'tracker',
    connectionLimit: 20,
    dateStrings: 'date',
    multipleStatements: true,
  },
  JWT_SECRET: 'your random string',
  oauth: {
    github: {
      devClientID: ' ',
      devClientSecret: ' ',
      devCallbackURL: 'http://localhost:3000/api/auth/github/callback',
      clientID: ' ',
      clientSecret: ' ',
      callbackURL: 'http://deploy address/api/auth/github/callback',
    },
  },
  session: {
    HttpOnly: true,
    secret: 'your random string',
    resave: false,
    saveUninitialized: true,
    store: new MySQLStore({
      host: 'your db server host address',
      user: 'mysql user name',
      password: 'mysql password',
      port: 3306,
      database: 'tracker',
      // Whether or not to automatically check for and clear expired sessions:
      clearExpired: true,
      // How frequently expired sessions will be cleared; milliseconds:
      checkExpirationInterval: 1000 * 60 * 15, // 만료된 세션 체크 간격 15분
      // The maximum age of a valid session; milliseconds:
      expiration: 1000 * 60 * 60, // 세션 만료시간 60분
    }),
  },
};

export default config;

```