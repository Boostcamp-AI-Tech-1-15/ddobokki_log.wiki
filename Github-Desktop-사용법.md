# Github Desktop 사용법
> 이미지가 많아서 보기 힘들수도 있지만! 최대한 자세히 적어보았습니다 ㅎㅎ

[다운로드 링크](https://desktop.github.com/)  

---
## 목차
- [개인 Repository에 commit](#개인-Repository에-commit)  
  - [내 컴퓨터에 Repository Clone하기](#1-내-컴퓨터에-Repository-Clone하기)
  - [파일 올리기](#2-파일-올리기)
- [branch에 commit](#branch에-commit)  
- [Fork한 Repository에 commit](#Fork한-Repository에-commit)  

---
## 개인 Repository에 commit
### 1. 내 컴퓨터에 Repository Clone하기
#### 1)
<img src="https://user-images.githubusercontent.com/45448731/128685562-8e63cd40-879a-4d5e-b9e0-505e5a5bb1b7.png" width="50%" height="50%">  

- 클릭
<br>

#### 2)
<img src="https://user-images.githubusercontent.com/45448731/128685608-fd476bc4-e578-4708-8ed6-c1f1a4bf5483.png" width="50%" height="50%">  

- Add 버튼 클릭  
<br>

#### 3) 
![image](https://user-images.githubusercontent.com/45448731/128685734-df86f3a3-104b-4f0d-a967-416c53a483cd.png)
- Clone repository 클릭
<br>

#### 4) 
<img src="https://user-images.githubusercontent.com/45448731/128686369-6898d0cb-0231-43df-9e25-54d5fbe229dd.png" width="40%" height="40%">  

- 복제할 저장소 선택하고 `Clone`누르기
<br>

#### 5) 
![image](https://user-images.githubusercontent.com/45448731/128686166-92c1c72b-f363-4293-99d4-3bb5b6223603.png)
- 지정한 경로에 Clone 되었음을 확인 가능  

<br><br>


### 2. 파일 올리기
#### 1) 아까 그 폴더에 파일 올림
![image](https://user-images.githubusercontent.com/45448731/128686788-9d181114-8b4a-442a-9c98-49e68de6c8bc.png)
- test.txt파일을 추가한 모습
<br>

#### 2) 
<img src="https://user-images.githubusercontent.com/45448731/128687015-3fc0abac-33b7-4012-8860-6fe930804d3b.png" width="60%" height="60%">  

1) 방금 올린 파일을 확인 가능, 커밋 할 파일 선택
2) 커밋 내용 작성
3) 브랜치(4))에 업로드
4) 현재 브랜치 설정 확인 : main으로 되어있음
5) `Fetch orgin` 눌러야지 깃허브에 올라감에 유의하세요!!
  - 만약에 웹 상에서 수정 후 수정된 내용을 다시 내 컴퓨터에 받아올 때에도 5) 버튼 누르면 됩니다!

<br><br>

---
## branch에 commit
#### 1) 웹상, 혹은 Github Desktop에서 branch 생성
<img src="https://user-images.githubusercontent.com/45448731/128687672-ad402c78-d3c2-4b07-9359-ca4549de6ce1.png" width="30%" height="30%">  

- 자기 repository에 가서 branch를 생성합니다
<br>

<img src="https://user-images.githubusercontent.com/45448731/128687984-18198cc6-49e7-4e87-a3c0-5e6e7c7e1ae9.png" width="50%" height="50%">  

- github desktop에서 만들었을 때에는 `public branch`를 눌러야지 웹 상에 반영됩니다!!
<br>

#### 2)
<img src="https://user-images.githubusercontent.com/45448731/128688774-ec17b6cd-80b4-4e7e-8f55-c52d5f07c75b.png" width="50%" height="50%">  

- 올릴 branch를 선택하고 [개인 Repository에 commit](#개인-Repository에-commit) 단계에서 생성된 폴더 경로에 파일을 올려주세요
<br>

#### 3)
![image](https://user-images.githubusercontent.com/45448731/128689570-8c75e349-1e2a-4e5e-b2c9-5769498612e1.png)
- 커밋할 브랜치로 설정되어 있는가 잘 확인하고! 올리시면 됩니다
<br>

#### 4)
![image](https://user-images.githubusercontent.com/45448731/128689764-13017e6b-f385-40e8-8d79-02ba3a498e2e.png)
- 올리셨다면 pr도 잊지 마세요ㅎㅎ

<br><br>

---
## Fork한 Repository에 commit
#### 1)
![image](https://user-images.githubusercontent.com/45448731/128689880-d9b79932-9326-489f-b4dd-d7e212b69d8a.png)
- repository를 fork 한 다음에
<br>

#### 2)
<img src="https://user-images.githubusercontent.com/45448731/128690102-29f20f77-29fa-4bb3-aeb1-5e5aab0a7604.png" width="30%" height="30%">  

- [개인 Repository에 commit](#개인-Repository에-commit) 단계와 같이 fork하신 후 진행하시면 됩니다! 대신에 원본 repo 말고 방금 fork한 위치의 repository를 clone 해야합니다
- 이후 과정은 [개인 Repository에 commit](#개인-Repository에-commit) 과 같이 하면 됩니다.

#### 3)
- pr 잊지 말아주세요!!