# How to use github Wiki
## Basics
 - public project 는 wiki 가 가능하다.
   + private 는 돈을 내고 쓰면 가능하다.
     * 인당 월 4$ 정도 
     * 4 * 12 * 7명 = 350-14 = 336$ * 1300 = 43만원 정도
 - Editing 은
   + 기본적으로 markdown 문법으로 그냥 작성 가능
   + Chrome 브라우저에 markdown 설치하면, 작성중인 문서를 바로 확인 가능하고, 작성후에 여기로 복붙 (copy paste) 하거나
   + VSCode 에 markdown 이 지원됨으로, 여기서 쓰고, 복붙 하면 됨
 - image 는 ?
   + 그냥 drag and drop 도 되고, 
   + copy paste 도 됨, 자동으로 URL 이 생김
   + ![image](https://user-images.githubusercontent.com/5917573/217703657-5adddbc6-53e0-46fa-b05b-cb93c952c976.png)

 - 첨부파일은 ?
   + github 에 넣고, 이를 link 를 걸면 될것 같음 
   + wiki 용 전용 git 을 만들고, 이에 대해서 파일을 넣어두면 됨.
   + wiki 용 git 을 file server 로 사용하면 됨.
   + 파일을 drag and drop 하면 자동으로 git 에 파일이 올라가고, wiki 에 link 가 생김. 25M 까지 가능, 비디오는 100M

 - 신규 page 는 
   + [[새로운페이지]]
   + [[신규 org 페이지]]

 - table 은 
   + markdown 문법 밖에 되지 않는데...
   + https://www.tablesgenerator.com/markdown_tables
   + [tablegenerator](https://www.tablesgenerator.com/markdown_tables)

 - notion, redmine 과 연계
   + [[Notion , redmine 연계]]

## wiki markdown 문법 (github markdown 문법)
 - 기본 - [기본 문법](https://docs.github.com/ko/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/quickstart-for-writing-on-github)
 - 신규 추가 page 는 
   + [[new page name 하고 닫으면 됨.
 - 언급하기
 - 삭제라인
   + ~~ 를 쓰고 닫으면 됨
   + ~~이렇게 쓰고 닫기~~
 - bold 는 **
 - all bold 는 ***
 - [스타일링](https://docs.github.com/ko/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax#styling-text)
 - 코드 
   + \`\`\` 을 쓰고 언어를 적고 내용을 쓴후에 닫으면 됨. \`\`\`
   + ```python
     def python_fuc():
         return
    ```
 - task 는 \[ \] 를 쓰면됨
   + [ ] 업무1 #1
   + [ ] 업무2 #3
 - folding 은 \<detail> 를 사용
   + <details> 접히는 단락
       이렇게 쓴다.
   + </details>
 - 다이어그램 은 memaid 를 쓴다. 
   + \`\`\`mermaid 하고 쓴다. 
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```
 - 파일 
  + excel 
    * [개발이력프로파일양식.xls](https://github.com/iotdevub/testgit/files/10719475/default.xls)

## 업무 관리
 - projects 를 git 과 별개로 구성할수 있음.
 - projects 에서 item 을 추가하면, draft 로 생성이 되고, git 에 연동하면, git 에 issue 란에 같이 공유됨.
 - 전체 업무를 하나의 project 에서 관리하고, git 별로 할당하면, 해당 업무는 그 git 에 가면 별도로 볼수 있게 됨

## table
 - csv, excel 등등을 table generator 에서 copy paste 가 됨으로, 거기서 만들어서, 여기에 붙이면 좋음.

## 검색
 - 검색용키워드유원에이이야
 - 검색은 기보적으로 잘 됨.

## 복작한 다이어그램
 - 복잡한 다이어그램은 draw.io 를 사용한다.
   + draw.io windows app 을 설치한다. [draw.io-20.8.16-windows-installer.exe](https://github.com/jgraph/drawio-desktop/releases/download/v20.8.16/draw.io-20.8.16-windows-installer.exe)
   + 앱에서 그림을 그리고, 내보내기 -> png 또는 SVG -> 파일로 저장 -> wiki 에 drag and drop 넣는다.
   ![제목 없는 다이어그램 drawio](https://user-images.githubusercontent.com/5917573/218419317-036473f3-fc56-4efa-b026-01b29d724545.svg)
