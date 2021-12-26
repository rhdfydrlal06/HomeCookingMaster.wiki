# RDB
## DB Diagram
<img width="1353" alt="DB diagram" src="https://user-images.githubusercontent.com/87285070/147098838-8a34064b-171d-4f90-8877-af7d8c1e38f1.png">

## Models
<details markdown="1">
<summary>User (사용자 정보 DB)</summary>
<br>

- **id** - 사용자 id [db.Integer, primary_key=True, nullable=False, autoincrement=True]
- **email** - 이메일 [db.String(n), nullable=False]
- **password** - 비밀번호 [db.String(n), nullable=False]
- **nickname** - 사용자 닉네임 [db.String(n), nullable=False]
- **img** - 프로필 사진 [db.String(n)]
- **intro** - 한 줄 소개 [db.Text]
- **Experience** - 사용자 경험치 [db.Integer, nullable=False]
<br>
</details>

<details markdown="1">
<summary>Food (음식 DB)</summary>
<br>

- **id** - 음식 id [db.Integer, primary_key=True, nullable=False, autoincrement=True]
- **name** - 음식 이름 [db.String(n), nullable=False]
- **category_l** - 대분류, 음식 카테고리(밥, 국, 반찬 등) [db.String(n), nullable=False]
- **category_m** - 중분류, 음식 카테고리(밥, 국, 반찬 등) [db.String(n), nullable=False]
- **category_s** - 소분류, 음식 카테고리(밥, 국, 반찬 등) [db.String(n), nullable=False]
- **size** - 1회 제공량 [db.Integer]
- **kcal** - 1회 제공량 당 칼로리 [db.Integer]
<br>
</details>

<details markdown="1">
<summary>Recipe (레시피 정보 DB)</summary>
<br>

- **id** - 레시피 정보 id [db.Integer, primary_key=True, nullable=False, autoincrement=True]
- **name** - 레시피 이름 [db.String(n), nullable=False]
- **Food_id** - 음식 id [db.Integer, db.ForeignKey('Food.id', ondelete="CASCADE", onupdate="CASCADE"), nullable=False]
- **img** - 음식 이미지 [db.String(n)]
- **like** - 좋아요 수 [db.Integer, nullable=False]
- **views** - 조회 수 [db.Integer, nullable=False]
- **servings** - 몇 인분 [db.String(n)]
- **difficulty** - 난이도 [db.String(n)]
- **cooking time** - 예상 시간 [db.String(n)]
<br>
</details>

<details markdown="1">
<summary>Recipe_ingredient (레시피 재료 DB)</summary>
<br>

- **id** - 레시피 재료 id [db.Integer, primary_key=True, nullable=False, autoincrement=True]
- **name** - 재료 이름 [db.String(n), nullable=False]
- **recipe_id** - 레시피 id [db.Integer, db.ForeignKey('Recipe.id', ondelete="CASCADE", onupdate="CASCADE"), nullable=False]
- **amount** - 필요한 재료의 양 [db.String(n), nullable=False]
<br>
</details>


<details markdown="1">
<summary>Recipe_process (레시피 과정 DB)</summary>
<br>

- **id** - 레시피 id [db.Integer, primary_key=True, nullable=False, autoincrement=True]
- **recipe** - 레시피 [db.Text, nullable=False]
- **Step** - 레시피 순서 [db.Integer, nullable=False]
- **recipe_id** - 레시피 id [db.Integer, db.ForeignKey('Recipe.id', ondelete="CASCADE", onupdate="CASCADE"), nullable=False]
- **img** - 해당 순서의 레시피 이미지 [db.String(n)]
<br>
</details>


<details markdown="1">
<summary>Recipe_like (좋아요 DB)</summary>
<br>

- **id** - 좋아요 id [db.Integer, primary_key=True, nullable=False, autoincrement=True]
- **recipe_id** - 레시피 id [db.Integer, db.ForeignKey('Recipe.id', ondelete="CASCADE", onupdate="CASCADE"), nullable=False]
- **user_id** - 사용자 id [db.Integer, db.ForeignKey('User.id', ondelete="CASCADE", onupdate="CASCADE"), nullable=False]
<br>
</details>


<details markdown="1">
<summary>Post (댓글 DB)</summary>
<br>

- **id** - 댓글 id [db.Integer, primary_key=True, nullable=False, autoincrement=True]
- **user_id** - 사용자 id [db.Integer, db.ForeignKey('User.id', ondelete="CASCADE", onupdate="CASCADE"), nullable=False]
- **recipe_id** - 레시피 id [db.Integer, db.ForeignKey('Recipe.id', ondelete="CASCADE", onupdate="CASCADE"), nullable=False]
- **post** - 댓글 내용 [db.Text]
- **img** - 댓글에 사진이 첨부되어 있을 경우 [db.String(n)]
- **timestamp** - 댓글 작성 시간 [db.DateTime(), nullable=False]
<br>
</details>
