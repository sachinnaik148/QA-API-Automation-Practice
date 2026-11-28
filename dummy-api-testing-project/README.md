# Dummy API Testing Project

A beginner-friendly Postman collection for practicing manual API testing and basic automated API checks.

## API under test
JSONPlaceholder: https://jsonplaceholder.typicode.com

This is a public fake REST API intended for testing and learning. It does not persist changes like a real production backend.

## Included requests
- GET all posts
- GET post by ID
- POST create a post
- PUT update a post
- PATCH partially update a post
- DELETE a post
- GET all users

Each request includes basic Postman test scripts for status codes and response content.

## Import into Postman
1. Open Postman.
2. Click **Import**.
3. Select `Dummy_API_Testing_Collection.postman_collection.json`.
4. Open the imported collection.
5. Run individual requests, or select the collection and click **Run**.
6. Check the **Test Results** tab for passed/failed checks.

## Run with Newman (optional)
If Node.js is installed:

```bash
npm install -g newman
newman run Dummy_API_Testing_Collection.postman_collection.json
```

## Notes
- The collection uses a collection variable named `baseUrl`.
- The default `postId` is `1`.
- JSONPlaceholder simulates write operations; POST/PUT/PATCH/DELETE responses do not permanently change its sample data.
