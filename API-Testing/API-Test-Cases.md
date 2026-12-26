# API Test Cases

These are the test cases I created while practicing API testing with Postman and DummyJSON.

## API-PROD-001: Get All Products

**Method:** GET

**Endpoint:** `https://dummyjson.com/products`

**Test Steps:**
1. Send a GET request to the endpoint.
2. Check the response status code.
3. Check that the products field is an array.
4. Check that the product list is not empty.
5. Check that product titles are strings.
6. Check that all product prices are numbers greater than zero.

**Expected Result:**
- Status code is 200.
- Products are returned successfully.
- Product data has the expected structure.

**Result:** PASS

## API-PROD-002: Add a Product

**Method:** POST

**Endpoint:** `https://dummyjson.com/products/add`

**Test Data:**
```json
{
  "title": "QA Test Laptop",
  "price": 1500,
  "description": "Laptop for API testing",
  "category": "laptops"
}
```

**Expected Result:**
- Status code is 201.
- Response contains a product ID.
- Product title and price match the request.

**Result:** PASS

## API-PROD-004: Update Product Price

**Method:** PATCH

**Endpoint:** `https://dummyjson.com/products/1`

**Test Data:**
```json
{
  "price": 2000
}
```

**Expected Result:**
- Status code is 200.
- Response price is 2000.
- Product title field exists in the response.

**Result:** PASS

## API-PROD-005: Delete a Product

**Method:** DELETE

**Endpoint:** `https://dummyjson.com/products/1`

**Expected Result:**
- Status code is 200.
- Response contains a product ID.
- Product is marked as deleted.

**Result:** PASS

**Note:** DummyJSON is a mock API. The create, update, and delete operations are simulated.
