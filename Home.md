### 변수 지정

회원 가입 - 아이디(uid) , 비밀번호(pwd) , 닉네임(name) / db저장
로그인 - 아이디(uid) , 비밀번호(pwd) / db에서 확인해서 로그인 세션에 저장
사진 업로드 - 사진(photo) , 내용(content) / db저장 / 여러장
댓글 - 댓글(comment) , session / db저장
좋아요 - 좋아요갯수(like_count) , 좋아요 누른 아이디 리스트(like_list) / db저장
* 피드 아이디 번호에 like_count 증가 if like_list in session_id: like_count -1 좋아요 unlike
