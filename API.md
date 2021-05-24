# API
## 목차 
- [auth](#auth)
	- [login](#login)
	- [logout](#logout)
	- [id 찾기](#id-찾기)
	- [pw 찾기](#pw-찾기)
	- [pw 변경](#pw-변경)
	- [회원가입 관리](#회원가입-관리)
		- [회원가입](#회원가입)
		- [E-mail 인증](#e-mail-인증)
		- [E-mail 메일 재전송...? 일단 두자 한번에 가라고 해 그냥  후..](#e-mail-메일-재전송-일단-두자-한번에-가라고-해-그냥--후)
		- [E-mail 중복 검사](#e-mail-중복-검사)
		- [이름 중복 검사](#이름-중복-검사)
		- [아이디 중복 검사](#아이디-중복-검사)
- [note](#note)
	- [내 노트 가져오기](#내-노트-가져오기)
	- [공유 노트 가져오기](#공유-노트-가져오기)
	- [노트 관리](#노트-관리)
		- [노트 생성](#노트-생성)
		- [노트 수정](#노트-수정)
		- [노트 삭제](#노트-삭제)
- [folder](#folder)
	- [폴더 생성](#폴더-생성)
	- [폴더 읽기](#폴더-읽기)
	- [폴더 수정](#폴더-수정)
	- [폴더 삭제](#폴더-삭제)

## auth

|  | API Path |Method| 설명 |
| -------- | -------- | -------- | -------- |
| login   | /auth/login  |post| 로그인             |
| logout  | /auth/logout |post| 로그아웃            |
| find-id | /auth/find-id|post| 아이디 찾기         |
| find-pw | /auth/find-pw|post| 비밀번호 찾기(변경)  |
| change-pw | /auth/change-pw|post| 비밀번호 변경  |
| reg | /reg|post| 회원가입  |
| reg-e-mail | /reg/email|get| e-mail 인증 |
| reg-e-mail-dup | /reg/emaildup|post| e-mail 중복 검사  |
| reg-name | /reg/namedup|post| 이름 중복 검사  |
| reg-id-dup | /reg/iddup|post| 아이디 중복 검사 |

### login
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "id": "id",
        "pass": "pass"
    }
    ```
    
    </details>
    
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        - 미정
    - state 400
        ``` json
        {
            "result": false,
            "message": "Login Fail"
        }
        ```
    
    </details>
    

### logout
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
       
        
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
       
        
    </details>

### id 찾기
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
    ``` json
    {
        "email" : "email"
    }
    ```
       
        
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Find Id Success"
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "Find Id Fail"
        }
        ``` 
        
    </details> 

### pw 찾기
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "id" : "id",
        "email" : "email"
    }
    ```
       
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Find Pass Success"
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "Find Pass Fail"
        }
        ``` 
        
    </details> 


### pw 변경
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    
       
        
    </details> 
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
       
        
    </details>

### 회원가입 관리
#### 회원가입
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
    ``` json
    {
        "name" : "name",
        "id" : "id",
        "pass" : "pass",
        "email" : "email"
    }
    ```
        
    </details> 
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Sign up Success"
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "Sign up Fail"
        }
        ``` 
        
    </details> 

#### E-mail 인증
- req
    - none
        
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Email Authentication Success"
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "Email Authentication Fail"
        }
        ``` 
        
    </details> 
        
    

#### E-mail 메일 재전송...? 일단 두자 한번에 가라고 해 그냥  후..
#### E-mail 중복 검사
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "email" : "email"
    }
    ```
       
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Pass Email Check"
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "This Email already exists"
        }
        ``` 
        
    </details> 
    
#### 이름 중복 검사
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "name" : "name"
    }
    ```
     
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Pass Name Check"
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "This Name already exists"
        }
        ``` 
    
        
    </details>
#### 아이디 중복 검사
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
    ``` json
    {
        "id" : "id"
    }
    ``` 
        
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Pass Id Check"
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "This Id already exists"
        }
        ``` 
    
        
    </details>


## note

|  | API Path |Method| 설명 |
| -------- | -------- | -------- | -------- |
| get-note| /note/getnote|get|내 노트 가져오기|
| get-share-note| /note/getsharenote|get|공유노트 가져오기|
| create-mynote | /mynote/create | post|노트 생성|
| update-mynote | /mynote/update | patch|노트 수정|
| delete-mynote | /mynote/delete | delete|노트 삭제|

### 내 노트 가져오기
- req
    - none
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Get Note Success",
            "note":{
                "idx":"idx",
                "userIdx":"userIdx",
                "context":"context",
                "category": {
                    "name":"name"
                },
                "isPublic":"isPublic",
                "template": {
                    "name":"name",
                    "template_context":"template_context",
                },
                "path":"path",
                "parentFolderId":"parentFolderId",
                "update_at":"update_at",
                "create_at":"create_at"
            }
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "Get Note Fail"
        }
        ``` 
    
    </details>
    

### 공유 노트 가져오기
- req
    - none
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
        
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Get Note Success",
            "note":{
                "idx":"idx",
                "userIdx":"userIdx",
                "context":"context",
                "category": {
                    "name":"name"
                },
                "isPublic":"isPublic",
                "template": {
                    "name":"name",
                    "template_context":"template_context"
                },
                "path":"path",
                "parentFolderId":"parentFolderId",
                "update_at":"update_at",
                "create_at":"create_at"
            }
        }
        ``` 
    - state 400
        ``` json
        {
            "result" : false,
            "message" : "Get Note Fail"
        }
        ``` 
    
    </details>

### 노트 관리

#### 노트 생성
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "noteContext" : "noteContext",
        "category" : "category",
        "isPublic" : "isPublic",
        "template" : "template",
        "path" : "path",
        "parentFolderId" : "parentFolderId"
    }
    ```
    
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result": true,
            "message": "Create Success"
        }
        ```
    
    - state 400
        ``` json
        {
            "result": false,
            "message": "Create Fail"
        }
        ```
    
    </details>
    

#### 노트 수정
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json 
    (수정 정보만 보내기)
    {
        "noteIdx" : "noteIdx",
        "noteContext" : "noteContext",
        "category" : "category",
        "isPublic" : "isPublic", 
        "template" : "template",
        "path" : "path",
        "parentFolderId" : "parentFolderId"
    }
    ```
    
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result": true,
            "message": "Update Success"
        }
        ```
    
    - state 400
        ``` json
        {
            "result": false,
            "message": "Update Fail"
        }
        ```
    
    </details>

#### 노트 삭제
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "noteIdx":"noteIdx"
    }
    
    ```
    
    </details>
- res
    <details>
    <summary> <b>상세 정보</b> </summary>
    
    - state 200
        ``` json
        {
            "result": true,
            "message": "Delete Success"
        }
        ```
    
    - state 400
        ``` json
        {
            "result": false,
            "message": "Delete Fail"
        }
        ```
    
    
    </details>

## folder

| | API Path | Method | 설명 |
| ------- | ------- | ------- | ------- |
| create-folder | /folder | post | 폴더 생성하기 |
| read-folder | /folder | get | 폴더 읽어오기 (기준 폴더 하위 정보) |
| update-folder | /folder | patch | 폴더 수정하기 |
| delete-folder | /folder | get | 폴더 삭제하기 |

### 폴더 생성
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "name":"name",
        "path": "path",
        "parent_folder_idx" : "parent_folder_idx"
        
    }
    ```
    
    </details>

- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result": true,
            "message": "Folder Create Success"
        }
        ```
    - state 400
        ``` json
        {
            "result" : false,
            "message": "Folder Create Fail"
        }
        ```
    
    </details>


### 폴더 읽기
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "folderIdx" : "folderIdx"
    }
    ```
        
    </details>

- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Read Success",
            "folders":[
                {folder 객체}
            ],
            "notes":[
                {note 객체}
            ]
        }
        ```
    - state 400
        ``` json
        {
            "result" : false,
            "message": "Read Fail"
        }
        ```
    
    </details>
    
### 폴더 수정
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "name":"name",
        "path": "path",
        "parent_folder_idx" : "parent_folder_idx"
        
    }
    ```
    
    </details>

- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result": true,
            "message": "Folder Update Success"
        }
        ```
    - state 400
        ``` json
        {
            "result" : false,
            "message": "Folder Update Fail"
        }
        ```
    
    </details>
    
### 폴더 삭제
- req
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    ``` json
    {
        "folderIdx": "folderIdx"
    }
    ```
    
    </details>

- res
    <details>
    <summary> <b>상세 정보</b> </summary> 
    
    - state 200
        ``` json
        {
            "result" : true,
            "message" : "Delete Success"
        }
        ```
    - state 400
        ``` json
        {
            "message": "Folder Delete Fail"
        }
        ```
    
    </details>