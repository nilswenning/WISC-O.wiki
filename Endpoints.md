You can try the commands out under <http://your-ip:8000/docs>

# API Endpoints

## Authentication

### Get API Key
- **Endpoint:** `/v1/getApiKey`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `username` (string) *
  - `password` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

## Job Management

### Create File Download Job
- **Endpoint:** `/v1/createDlJob`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `url` (string) *
  - `settings` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

### Create File
- **Endpoint:** `/v1/createJob`
- **Method:** POST
- **Request Body:** `multipart/form-data`
  - `files` (array of strings) *
  - `settings` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

### Get Job Result
- **Endpoint:** `/v1/getJobResult`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `jobid` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

### Get Job
- **Endpoint:** `/v1/getJob`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `jobid` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

### Get Jobs
- **Endpoint:** `/v1/getJobs`
- **Method:** POST
- **Response:**
  - `200`: Successful Response (application/json)

### Restart Job
- **Endpoint:** `/v1/restartJob`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `jobid` (string) *
  - `settings` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

### Resummarize
- **Endpoint:** `/v1/resummarize`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `jobid` (string) *
  - `settings` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

## Download Management

### Download Single File
- **Endpoint:** `/v1/dlSingle`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `jobid` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

### Download Zip
- **Endpoint:** `/v1/dlZip`
- **Method:** POST
- **Response:**
  - `200`: Successful Response (application/json)

### Get Zip File Name
- **Endpoint:** `/v1/getZipFileName`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `settings` (string or null)
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

## User Management

### Get User Info
- **Endpoint:** `/v1/getUserInfo`
- **Method:** POST
- **Response:**
  - `200`: Successful Response (application/json)

### Get Quota
- **Endpoint:** `/v1/getQuota`
- **Method:** POST
- **Response:**
  - `200`: Successful Response (application/json)

## Webhook

### Receive Webhook
- **Endpoint:** `/webhook/`
- **Method:** POST
- **Request Body:** `application/json`
  - `source` (string)
  - `job_id` (string)
  - `success` (boolean)
  - `url` (string)
  - `filename` (string)
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

## Miscellaneous

### Commands
- **Endpoint:** `/v1/commands`
- **Method:** POST
- **Request Body:** `application/x-www-form-urlencoded`
  - `command` (string) *
- **Response:**
  - `200`: Successful Response (application/json)
  - `422`: Validation Error (application/json)

### Get Server Options
- **Endpoint:** `/v1/getServerOptions`
- **Method:** POST
- **Response:**
  - `200`: Successful Response (application/json)
