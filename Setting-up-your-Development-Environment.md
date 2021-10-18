Bạn có thể khởi động ứng dụng trên các hệ điều hành khác nhau như Windows, MacOS hay nhà Linux. Ở đây mình đang sử dụng MacOS nên mình sẽ hướng dẫn chi tiết hơn (tương tự vậy với Linux) còn bạn sử dụng Windows thì có thể sử dụng Docker để triển khai (Update Windows 10 có WSL2 dễ dàng triển khai ứng dụng rồi)

## Khởi động ứng dụng
### 1. Macos (hay Linux)

Phiên bản NodeJS phải là 12.x.x. Các bạn tham khảo cấu hình của mình [ở đây](#go-config-mine)

1. Cài đặt NodeJS (tất nhiên rồi). Các bạn tham khảo cài đặt [ở đây](https://nodejs.org/en/download/releases/)
2. Cài MeteorJS (do thằng Rocket.chat này viết bằng framework MeteorJS). Các bạn tham khảo cài đặt [ở đây](https://www.meteor.com/developers/install)
3. Clone repo về:

```sh
git clone https://github.com/thangtranse/Rocket.Chat.git
```
4. Di chuyển vào thư mục vừa Clone và cài đặt thư viện
```sh
$ cd Rocket.Chat
$ meteor npm install
```
5. Khởi động ứng dụng thôi
```sh
meteor
```

### 2. Docker image & Docker compose

1. Tương tự các bước 1, 2, 3, 4 ở mục 1
2. Build ứng dụng 
```sh
$ meteor build --directory /tmp/build
```
3. Copy Dockerfile
```sh
$ cp .docker/Dockerfile /tmp/build
```
4. Di chuyển vào thư mục đã build và thực hiện build Docker Image
```sh
$ cd /tmp/build/
$ docker build -t rocketchat .
```
5. Khởi động Image bằng Docker-compose
```sh
$ cd ${Your_path_repo_Rocket_chat}/Rocket.Chat
$ vim docker-compose.yml

> Đổi tên
services:
  rocketchat:
    image: registry.rocket.chat/rocketchat/rocket.chat:latest
> Thành
services:
  rocketchat:
    image: rocketchat
> Lưu lại nhe ":wq"

$ docker-compose up
```

### 2. Docker Compose mặc định

```sh
$ cd ${Your_path_repo_Rocket_chat}/Rocket.Chat
$ docker-compose up
```

## <a name="go-config-mine"></a> Cấu hình mình đang sử dụng

Bạn tham khảo cấu hình mình đang sử dụng nhé

```sh
$ node --version
v12.22.7
$ npm --version
6.14.15
$ node-gyp --version
v8.2.0
$ python --version
Python 2.7.16
$ meteor --version
Meteor 2.4
```

Cấu hình MeteorJS

```sh
$ meteor npm --version
6.14.12
$ meteor node --version
v12.22.1
```

## Các lỗi mình hay gặp và cách xử lý

### 1. Lỗi thư viện khi khởi động ứng dụng:

Đọc xem lỗi thư viện là gì thường nó sẽ hướng dẫn bạn cách xử lý luôn (hãy làm theo)

1. Xóa thư mục "node_modules"
2. Xóa thư mục ".meteor/local"
3. Xóa file "package-lock.json"
4. Cài lại thư viện "meteor npm i"

### 2. Lỗi thư viện Sharp

Bạn nên kiểm tra lại phiên bản Python máy của mình hoặc cài lại, nếu máy bạn sử dụng **brew** hãy sử dụng cấu trúc bên dưới, Ubuntu thì **apt** thôi

```sh
brew install pkg-config cairo pango libpng jpeg giflib librsvg
```

Cài xong thực hiện lại bước 1 nhé
