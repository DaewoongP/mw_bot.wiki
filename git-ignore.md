# GITIGNORE

1. `.gitignore`파일은 txt 파일이 아니고, code 에디터를 통해 제작 해야 한다.

2. 항상 최상위 디렉토리에 존재

3. 문법

   ```python
   # : 주석
   
   # .a 파일 무시
   *.a
   
   # ! 무시를 무시
   !test.a
   
   # 폴더 안의 모든 파일 무시
   test/
   
   # 폴더 안의 특정 파일 무시
   test/*.txt
   ```

4. 적용법 **(add 할때 `*`이 아닌 `.`으로 적용)**

   ```bash
   git rm -r --cached .
   git add .
   git commit -m "커밋 내용"
   ```

   