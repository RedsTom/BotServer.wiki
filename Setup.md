## Setup the API and your project

Actually, and until the end of the development phase of the project, BotServer will not be published to any maven repository. So, to use it, you'll have to manually compile the API project, and add is as a Jar dependency of your project.

To build the api, execute the following commands : 
```bash
git clone https://github.com/RedsTom/BotServer.git
cd BotServer

# If you have gradle installed
cd api
gradle build

# If you haven't gradle installed
./gradlew api:build
```

You will find the API compiled in the `BotServer/api/build/libs` folder.

You can now add it to your project.

⚠️ The API is included in the server, you mustn't compile it into your final jar file.