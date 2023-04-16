# Installation & Setup

## Installation

1. Install Go programming language from [here](https://go.dev/doc/install) 
2. Install Mongo DB from [here](https://www.mongodb.com/docs/manual/installation/)

## Database Setup


## Server Setup

1. Clone this repository and change directory
   
   ```shell
   git clone https://github.com/FulgurCode/school-erp-api
   cd school-erp-api
   ```

3. Create `.env` file
   
   ```shell
   touch .env
   ```

4. Store thease values in `.env`
   
   * `PORT`
     Port that server listen for requests
   
   * `SECRET_KEY`
     Secret key for cookie
   
   * `MONGODB_URI`
     Uri of mongodb database
   
   **Example**
   
   ```env
   PORT=9000
   SECRET_KEY=secret_key
   MONGODB_URI=mongodb://localhost:27017
   ```
5. Install go dependencies
   
   ```shell
   go mod tidy
   ```