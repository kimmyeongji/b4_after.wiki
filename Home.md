# Machine Learing  | B4 After Photos

# Github Page
[https://github.com/rippliny/b4_after](https://github.com/rippliny/b4_after)

# 프로젝트 개요

## 목표

- python package 중 Tensorflow 또는 Pytorch를 사용하여 이미지를 분류하는 웹서비스 구현
- 인식하려는 객체와 제공 서비스 목적에 따라 전이학습, 튜닝해서 모델을 학습

## 팀원 주요 역할

- Back-end :
    - django 프레임워크 : 고은혜, 정형빈
    - 사물인식 : 최동근
    - 이미지 메타데이터 추출 : 김명지
    - 속성별 분류 : 전다솔
- 팀원 모두 한 개 이상의 Back-End 기능 구현

# 주요 구현 기능

## Wireframe

[https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FX1JYsti1vN3tjnB5WqfD8l%2FB4_After%3Fnode-id%3D0%253A1](https://www.figma.com/embed?embed_host=notion&url=https%3A%2F%2Fwww.figma.com%2Ffile%2FX1JYsti1vN3tjnB5WqfD8l%2FB4_After%3Fnode-id%3D0%253A1)

![B4_After.PNG](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7a674534-fed0-4670-8f45-eda9ef748181/B4_After.png)

## 로그인

- DB에 저장된 username과 password를 비교하여 일치하지 않으면 오류 알림
- 만약 username이나 password가 빈칸으로 작성되었다면 오류 알림
- 로그인 완료 시 메인 페이지로 이동

## 회원 가입

- 로그인이 되어있지 않을 때만 회원 가입 페이지로 이동 가능
- 비밀번호와 비밀번호 확인이 일치하지 않으면 오류 알림
- 중복된 username 존재 시 오류 알림
- 회원 가입 완료 시 로그인 페이지로 이동

## 이미지 업로드

- DB에 이미지 파일 업로드

## 이미지 카테고리별 분류(메인페이지)

- 인물/사물 구분(Tensorflow 또는 pyTorch)
- 사물은 물체별로 구분

## 이미지 상세히 보기

- 이미지(왼쪽)와 사진 정보를 보여줌

## 이미지 상세 정보 열람

- 사진 메타데이터를 표시
    - 촬영 일자
    - 카메라 종류
    - 파일 이름
    - 업로드 방식
    - 저장상태
    - 촬영 장소

## 이미지 즐겨찾기 기능

- 이미지 상세 페이지에서 즐겨찾기(favorite와 유사) 클릭한 이미지만 보여주기

## 이미지 삭제 기능(휴지통으로 이동)

- 이미지 상세 페이지 또는 메인 페이지에서 삭제를 선택한 이미지를 휴지통으로 이동
- 휴지통 페이지에서 다시 한 번 이미지 삭제를 선택하면 데이터베이스에서 영구 삭제
- 복원을 선택하면 원래 페이지로 이미지 상태 되돌리기

# API 기능 명세

## DATABASE 구조(흐름)

![B4_After (2).png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/caa53e35-913c-4eb3-94ac-8e817a8e1e70/B4_After_(2).png)

# 추후 개선 예정인 기능(Github / Issues)

[개선 필요 사항](https://www.notion.so/b05294ca34714aa7b7d4951935d04025)](https://www.notion.so/b05294ca34714aa7b7d4951935d04025)