## How to use

### 1. Install the project dependencies

Go to the project's directory

- Type `cd major_project`
- Then, `npm install`

### 2. Create an account at [replicate](https://replicate.com/)

![create-account-in-replicate](public/create-account-in-replicate.png)

### 3. Go to the _API tokens_ page within your replicate account

![go-to-api-tokens](public/go-to-api-tokens.png)

### 4. Create your API token and copy it

![create-api-token](public/create-api-token.png)

### 5. Rename the `.env.example` file to `.env.local`

### 6. In `.env.local`, replace the placeholder _your_api_token_ with your API token

```
# Replace 'your-api-token' with your own API token from replicate
REPLICATE_API_TOKEN=your_api_token
```

### 7. Run the project

Back in your Terminal in the project directory, type `npm run dev`

### 8. See the running application in your browser at `localhost:3000`
