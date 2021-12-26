## Git 브랜치 구조
> <U>**master**</U>: 프로젝트 결과 브랜치 (코드 리뷰 받을 브랜치) <br>
> <U>**dev**</U>: 작업 브랜치 <br>
>> <U>**front**</U><br>
>> <U>**back**</U><br>
>> <U>**ML**</U><br>
> - [담당 - 이슈번호 - 작업내용]  ex) front-48-bugfix

<br><br>

## Git commit 메세지
| 종류 | 메세지 내용 |
|---|----|
|리팩토링|# refactor: Message|
|새로운 기능 추가|# task: Message|
|버그 수정|# fix: Message|
|문서|# docs: Message|
|스타일|# style: Message|

<br><br>

## GitLab 이슈 작성 방법
1. 사이드 메뉴 Issues → List 클릭 → New issue 클릭
   <details markdown="1">
   <summary>이미지</summary>

   ![img1](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/9d112fc9-77f0-4939-b373-e2cc52f0da4c/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211222T135729Z&X-Amz-Expires=86400&X-Amz-Signature=17df6879bd6fdc8cb09921b830ce89f940726a43be173cc1190e01e5a6559847&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
   </details>

2. Description - Choose a template 에서 해당하는 template 선택
   <details markdown="1">
   <summary>이미지</summary>

   ![img2](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e0468cc3-70c4-468c-8cd6-47afc3f5b773/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211222T140422Z&X-Amz-Expires=86400&X-Amz-Signature=145ede7bdded27ed3ed2e58c30590ce3b6fb0d16921d558aac0b62f2d01162c6&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
   ![img3](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/66b18a92-a11a-4193-bb7e-eab202dadcbb/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211222T140446Z&X-Amz-Expires=86400&X-Amz-Signature=b26b678db49a30b4026423a8023d64533c72fbd4ffe4ef696539c2a6cc8e6c66&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
   </details>

3. 머리말에 해당하는 부분을 복사해서 title에 붙여놓고 그 뒤에 이슈 title을 작성 (복사한 후 필요없는 부분은 삭제)
   <details markdown="1">
   <summary>이미지</summary>

   ![img4](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ad1b0dd2-3aeb-4274-9bf0-7eef830376c4/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211222T140540Z&X-Amz-Expires=86400&X-Amz-Signature=5987b2684a41fd063a931b80d59a979d52227b0f1c0e7924e0152910a5e47358&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
   ![img5](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/ff4bc301-c65b-4e21-887d-28ab3ceed403/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211222T140557Z&X-Amz-Expires=86400&X-Amz-Signature=ca30ff7b637bb042a78baf592fbb3e3158058631c2919ccc1fde98646cd4a253&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
   </details>

4. 내용 작성 후 Assignee, Milestone, Due date, Labels 지정
   <details markdown="1">
   <summary>이미지</summary>

   ![img6](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/932a51f0-67c5-4c4b-a0b6-29c417adac42/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211222%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211222T140636Z&X-Amz-Expires=86400&X-Amz-Signature=8e8c647d34660b69372413ce825d5ca7dfabd980e2fce3d6d1c2aedc19ae1958&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)
   </details>

5. Create issue 클릭