# Báo cáo thực hành kiểm thử API bằng Postman

## 1. Giới thiệu

Bài thực hành nhằm tìm hiểu công cụ Postman và áp dụng Postman để kiểm thử API. Postman hỗ trợ gửi các request HTTP như GET, POST, PUT, DELETE, kiểm tra response, status code, thời gian phản hồi và viết test script tự động.

## 2. Công cụ sử dụng

* Postman
* GitHub
* API kiểm thử: `https://reqres.in` hoặc API của hệ thống Fahasa nếu có
* Trình duyệt web

## 3. Các bước thực hiện

### 3.1. Tạo Collection trong Postman

Tạo một Collection mới có tên:

`Postman API Testing`



### 3.2. Kiểm thử API GET

Request:

```http
GET https://reqres.in/api/users?page=2
```

Kết quả mong đợi:

* Status code trả về là `200 OK`
* Response có danh sách người dùng
* Thời gian phản hồi hợp lý

Test script:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Response has data", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.data).to.be.an("array");
});
```



### 3.3. Kiểm thử API POST

Request:

```http
POST https://reqres.in/api/users
```

Body:

```json
{
  "name": "Nguyen Van A",
  "job": "Tester"
}
```

Kết quả mong đợi:

* Status code trả về là `201 Created`
* Response có thông tin `name`, `job`, `id`, `createdAt`

Test script:

```javascript
pm.test("Status code is 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Response contains user info", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.name).to.eql("Nguyen Van A");
    pm.expect(jsonData.job).to.eql("Tester");
});
```



### 3.4. Kiểm thử API PUT

Request:

```http
PUT https://reqres.in/api/users/2
```

Body:

```json
{
  "name": "Nguyen Van B",
  "job": "QA Engineer"
}
```

Kết quả mong đợi:

* Status code trả về là `200 OK`
* Response trả về dữ liệu đã cập nhật

Test script:

```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

pm.test("User is updated", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.name).to.eql("Nguyen Van B");
    pm.expect(jsonData.job).to.eql("QA Engineer");
});
```

### 3.5. Kiểm thử API DELETE

Request:

```http
DELETE https://reqres.in/api/users/2
```

Kết quả mong đợi:

* Status code trả về là `204 No Content`

Test script:

```javascript
pm.test("Status code is 204", function () {
    pm.response.to.have.status(204);
});
```

## 4. Bảng test case

| STT | Tên test case      | Method | API               | Dữ liệu đầu vào | Kết quả mong đợi                | Kết quả thực tế |
| --- | ------------------ | ------ | ----------------- | --------------- | ------------------------------- | --------------- |
| 1   | Lấy danh sách user | GET    | /api/users?page=2 | page=2          | Status 200, có danh sách user   | Pass            |
| 2   | Tạo user mới       | POST   | /api/users        | name, job       | Status 201, tạo user thành công | Pass            |
| 3   | Cập nhật user      | PUT    | /api/users/2      | name, job       | Status 200, cập nhật thành công | Pass            |
| 4   | Xóa user           | DELETE | /api/users/2      | user id = 2     | Status 204                      | Pass            |

## 5. Kết quả đạt được

Sau khi thực hiện kiểm thử bằng Postman, các API đều trả về đúng status code mong đợi. Các test script trong Postman chạy thành công và giúp kiểm tra tự động response của API.

## 6. Kết luận

Qua bài thực hành, em đã nắm được cách sử dụng Postman để kiểm thử API, bao gồm tạo Collection, gửi request GET, POST, PUT, DELETE, viết test script và kiểm tra kết quả trả về. Postman là công cụ hữu ích trong kiểm thử phần mềm, đặc biệt là kiểm thử API.

## 7. Link GitHub Repository

Link repo:https://github.com/duongphucnam/postman-api-testing



