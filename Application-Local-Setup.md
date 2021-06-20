First clone the repository into your location machine.
and then `cd` into the cloned dir.

## This application contains mainly two parts
1. back-end (ExpressJS) application
2. front-end (ReactJS) application

### 1. Setup BE
Install the dependencies by using `yarn`

after that you have to create a MongoDB URL. If you have installed MongoDB locally you may use something like `mongodb://127.0.0.1:27017/past-book`

lets create an `.env` file with the above information. Here is a sample env file
```
MONGO_URL='mongodb://127.0.0.1:27017/past-book';
```

### 2. Setup FE
Install the dependencies by using `yarn`

after successfully installation, create an env file with the correct configuration.

here is a sample env file
```
REACT_APP_STATIC_AUTHOR_ID='101'
REACT_APP_USER_IMAGES_URL='https://dev-pb-apps.s3-eu-west-1.amazonaws.com/collection/CHhASmTpKjaHyAsSaauThRqMMjWanYkQ.json'
```

then you are good to go with starting application by `yarn start`
