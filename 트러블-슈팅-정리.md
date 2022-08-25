# Content type'multipart/form-data boundary=----WebKitF;charset=UTF-8'not supported 에러

컨트롤러에서 @RequestBody를 이용하여 content데이터를 받고, @RequestParam을 이용하여 이미지 파일들을 multipart 형식으로 받아오려고 했는데, Post 요청했을 때 403 에러가 발생했다.  

@RequestBody에 대응하는 content-type이 application/json이고 MultipartFile의 경우 JSON 데이터를 사용할 수 없어, 여러 파일과 텍스트를 같이 body에 담아 컨트롤러에 보내서 업로드할 때 오류가 발생했다.

@RequestBody 대신 @RequestParam을 이용하여 content 데이터를 받았더니 에러가 해결되었다. 

--- 
# access Denied (Service: Amazon S3; Status Code: 403; Error Code: AccessDenied; 에러

s3 버킷에서 JSON으로 버킷의 객체에 대한 엑세스 권한(PutObject, DeleteObject, GetObject 등)정책을 작성하지 않은 상태에서 s3에 이미지를 업로드 하려해서 에러가 발생했었다. 정책을 작성해주었더니 에러가 해결되었다.

<img width="191" alt="image" src="https://user-images.githubusercontent.com/108969856/186628308-b77b6529-025d-44b3-add9-2df93904bebe.png">
