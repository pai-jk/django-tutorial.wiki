# GitHub Actions를 이용한 빌드 자동화 파이프라인 구축 : GitHub Actions CICD

### 1. Actions 을 위한 Secrets 값 설정

1. repository secrets 탭 클릭
   - secrets 값 설정을 위해선 repository의 `admin` 권한이 필요함
![image](https://github.com/pai-jk/django-tutorial/assets/88126382/dea168bf-938e-4f12-b03a-49b320340010)


2. 왼쪽 사이드 바의 `Secrets and Variables` 탭의 Actions 클릭 
   - 안보인다면 권한이 없는 것
![image](https://github.com/pai-jk/django-tutorial/assets/88126382/b97731fd-b066-4cad-be19-74a3dd4d701d)


3. `New repository secret` 클릭 

4. 원하는 이름과 내용을 넣으면 아래의 yml에서 이름으로 해당 secret 값을 가져와 사용 가능

   - SERVER_IP

   - SERVER_USERNAME

   - SERVER_KEY : pem 키를 사용 중이면 pem을 텍스트 파일로 읽어와 안의 내용을 넣으면 됨



### 2. Actions .yml 생성

1. github repository에서 Actions 텝으로 이동

![image](https://github.com/pai-jk/django-tutorial/assets/88126382/447df96c-98a2-4b96-941b-340e4165e2e3)


2. `set up a workflow yourself ` 클릭

![image](https://github.com/pai-jk/django-tutorial/assets/88126382/567a737b-8244-4fbe-b60e-f224e1dbda7c)

   - 기존의 다른 workflow가 있다면 `New workflow` 클릭 후 이동

![image](https://github.com/pai-jk/django-tutorial/assets/88126382/641182bf-6f19-4602-a4b3-bd5dffec8303)




3. repository명/.github/workflows/[ci.yml] 파일 생성 후 커밋 버튼 클릭

   - ci.yml 파일 내용 
     - 아래 내용을 사용하고자 하는 기준에 맞춰서 변경할 것

   ```yml
   # 1 워크플로의 이름 지정
   name: CI
   # 2 워크플로가 시작될 조건 지정
   on:
     push:
       branches: [ deploy ] # 해당 브랜치에 새로운 커밋이 push되면 아래 jobs의 내용이 실행됨
   jobs:
     deploy:
       runs-on: ubuntu-latest # 3 실행 환경 지정
       #4 실행스텝지정
       steps:
       - name: SSH로 외부 서버에 접속하여 컨테이너 업데이트
         uses: appleboy/ssh-action@master # 작업 분류: ssh로 외부 서버로 접속한다.
         with:
           host: ${{ secrets.SERVER_IP }} # secrets에서 설정한 값들
           username: ${{ secrets.SERVER_USERNAME }}
           key: ${{ secrets.SERVER_KEY }}
           script: |
             sudo docker ps
             
             # Git 레포지토리 업데이트
             cd /home/ubuntu/project/{repository}
             git pull
             git checkout -t remotes/origin/deploy
     
             # Docker 이미지 빌드
             docker build -t {image_name} . 
     
             # 현재 실행 중인 Docker 컨테이너 중지
             sudo docker kill {container_name} || true
             sudo docker rm {container_name} || true
     
             # 새로운 이미지로 Docker 컨테이너 시작
             docker run -d --restart=always --name={container_name} -p 8000:8000 {image_name}
   
             sudo docker ps
     
             # sudo docker image prune -f
   
   ```

4. 이후 `deploy` 브랜치에 push 하게되면  `Actions` 탭에서 위의 작업이 이뤄지는걸 볼 수 있음
![image](https://github.com/pai-jk/django-tutorial/assets/88126382/c3073d04-be78-4dc8-b44e-56d09250bdee)
