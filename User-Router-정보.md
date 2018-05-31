*  ### ```get.(/user)```

    <p>모든 User의 정보 객체를 반환</p>

    ```  
    response body 정보   
    {    
        _id: 고유 값,   
         email: String,    
         nickname: String,  
         post_code: Number,  
         address : String, 
         address_detail: String,
         phone: String,    
         role: String, default:'user'       
    }  
     ```


*    ### ```get.(/user/:email)```   

     email에 해당하는 user 정보를 반환   
   
     ```
     response body 정보
     {   
         _id: 고유 값,   
         email: String,   
         nickname: String, 
         post_code: Number,  
         address : String, 
         address_detail: String,
         phone: String,   
         role: String, default:'user'   
      }
      ```
 
*  ### ```post.(/user/login)```  

   ```
   request body정보   
   {    
      email: String,  
      password: String   
   }   
   ````

   ```
   response 정보   
   {   
       _id: 고유 값,   
       email: String,   
       nickname: String,   
       post_code: Number,
       address : String, 
       address_detail: String,  
       phone: String,   
       role: String, default:'user'   
   }   
   ```
 
    response 성공: status 200   
    password 불일치: status 301   
    email 불일치: status 302   

*   ###   ```post(/user)```   
    유저 정보를 저장   

    ```
    request body 정보   
    {   
       email: String,   
       password: String,   
       nickname: String,   
       post_code: Number,
       address : String, 
       address_detail: String,  
       phone: String,   
    }   
    ```

     request 성공: status 200   
     중복 email이 존재: status 301   
  
*  ###  ```delete.(/users/:email)```   
   유저 정보를 삭제   

   request 성공: status 200   
   에러: status 500   

*  ###  ```patch.(/users/:email)```   
   유저 정보 업데이트   

   ```
   request body 정보   
   {   
     수정하고자 하는 필드 명: String (여러 개 가능)   
   }   
   ```

   request 성공: status 200   
   에러: status 500   
 



