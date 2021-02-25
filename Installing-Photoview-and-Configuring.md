> # Installing Photoview and Configuring
> ## Download and Configuring the Repo

1. Clone the repository

`git clone https://github.com/photoview/photoview.git`

2. Go to cloned repository

`cd ~/photoview`

3. Build the web UI

`cd ./ui && npm install && npm run build`

4. Go back to the photoview directory by

`cd ..`
   
5. Copy the built web UI to the api directory:

`cp -r ./ui/dist ./api/ui`

6. Build the back-end

` cd ./api && go build -v -o photoview . `
   
7. Set config environment variables in .env file
    
    7.1 Copy the ./api/example.env to api/.env

`cp ./api/example.env ./api/.env`

    7.2 Change the following variables:
        
```
        MYSQL_URL to point to your mysql server
        API_LISTEN_PORT to the port you want the server to run on
        Comment outAPI_ENDPOINT and UI_ENDPOINT they will not be used
        Set SERVE_UI=1
        Uncomment PUBLIC_ENDPOINT and set it to the public url from which the server will be accessed, if it's only for your local network, set this to http://<the local ip of your server>:<the port specified in API_LISTEN_PORT>/
        Set DEVELOPMENT=0 to improve performance and security.

Your .env should look like below if you have followed the entire setup

```

# Copy this file to .env

PHOTOVIEW_DATABASE_DRIVER=mysql
PHOTOVIEW_MYSQL_URL=demonwarrior:Password@tcp(127.0.0.1)/photoview

# Specifies the connection string for the postgres database, if PHOTOVIEW_DATABASE_DRIVER is set to 'postgres'
# See https://www.postgresql.org/docs/current/libpq-ssl.html for possible ssl modes
# PHOTOVIEW_POSTGRES_URL=postgres://user:password@host:port/dbname?sslmode=(disable|allow|...)

# Specifies the filepath for the sqlite database, if PHOTOVIEW_DATABASE_DRIVER is set to 'sqlite'
# PHOTOVIEW_SQLITE_PATH=photoview.db

PHOTOVIEW_LISTEN_IP=localhost
PHOTOVIEW_LISTEN_PORT=4001

# The url from which the server can be accessed publicly
#PHOTOVIEW_API_ENDPOINT=http://localhost:4001/
#PHOTOVIEW_UI_ENDPOINT=http://localhost:1234/

# Path where media should be cached, defaults to ./media_cache
# PHOTOVIEW_MEDIA_CACHE=./media_cache

# Set to 1 for the server to also serve the built static ui files
PHOTOVIEW_SERVE_UI=1
# When PHOTOVIEW_SERVE_UI is 1, PHOTOVIEW_PUBLIC_ENDPOINT is used instead of PHOTOVIEW_API_ENDPOINT and PHOTOVIEW_UI_ENDPOINT
PHOTOVIEW_PUBLIC_ENDPOINT=http://localhost:4001/

# Enter a valid mapbox token, to enable maps feature
# A token can be created for free at https://mapbox.com
#MAPBOX_TOKEN=<insert mapbox token here>

# Set to 1 to set server in development mode, this enables graphql playground
# Remove this if running in production
PHOTOVIEW_DEVELOPMENT_MODE=0
```

8. Give the binary executable permissions by running

`chmod +x ./api/photoview`

9. Start the server

`cd ~/`

`cd ~/Downloads/photoview/api/`

`./photoview`

Now Photoview should be running succesfully
Terminal Should look like


```
demonwarrior@Gaming-Server:~/photoview/api$ ./photoview
2021/02/24 22:50:12 Connecting to MYSQL database: demonwarrior:Shaggers495@tcp(127.0.0.1)/photoview?multiStatements=true&parseTime=true

2021/02/24 22:50:12 /home/demonwarrior/photoview/api/database/database.go:156 SLOW SQL >= 200ms
[254.505ms] [rows:-] SELECT count(*) FROM information_schema.tables WHERE table_schema = 'photoview' AND table_name = 'users' AND table_type = 'BASE TABLE'
2021/02/24 22:50:12 Initializing scanner queue with 3 workers
2021/02/24 22:50:12 Queue waiting
2021/02/24 22:50:12 Periodic scan interval changed: disabled
2021/02/24 22:50:12 Scan interval runner: Waiting for signal
2021/02/24 22:50:12 Scan interval runner: New ticker detected
2021/02/24 22:50:12 Scan interval runner: Waiting for signal
2021/02/24 22:50:12 Executable worker not found: darktable
2021/02/24 22:50:12 Found executable worker: ffmpeg
2021/02/24 22:50:12 Photoview API endpoint listening at http://localhost:4001/api
2021/02/24 22:50:12 Photoview API public endpoint ready at http://localhost:4001/api
2021/02/24 22:50:12 Photoview UI public endpoint ready at http://localhost:4001/
```

10. Now go to any Browser and type

`http://localhost:4001` 

You Should be met with Photoview
