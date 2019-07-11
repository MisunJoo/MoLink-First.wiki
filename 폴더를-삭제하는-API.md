
## 폴더를 보여주는 API (getFolders)

- **End point: Get /api/v1/folders**
- Request header 

|       key       |           value            |
| :-------------: | :------------------------: |
| phone_uuid | askdnfoas39203e |

- Request body

  ```json
  {
    "id": 2,
    "parent_id": 1
  }
  ```

- Http status code: 200
- Response body

```json
{
    "code": 200,
    "msg": "폴더 조회 성공",
    "data": {
      	"siblings_folders":[
            {
              "id": 2,
              "name": "헤어스타일",
              "color": "#3F0099"
            },
            {
              "id": 3,
              "name": "뷰티상식", 
              "color": "#1DDB16"
            }
     	 ], 
      	"childern_folders":[
            {
              "id": 4,
              "name": "립취향",
              "color": "#FF5E00"
            },
            {
              "id": 5,
              "name": "친구추천",
              "color": "#FFE400"
            }
      	], 
     	"links" : [
            {
              "id": 1,
              "name": "2019 MLBB",
              "url": "www.naver.com"
            },
            {
               "id": 2,
               "name": "민감성 피부추천 폼클렌징",
               "url": "www.daum.net"
            }
      	]     
    }
}
```