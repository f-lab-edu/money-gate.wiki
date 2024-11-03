# Git Flow 전략 채택  
개발과 유지보수를 단계별로 작은 단위로 관리 할 수 있는 전략입니다.  
복잡성이 있는 디자인이지만 프로젝트를 세밀하게 장기적으로 관리하기에는 적합하다고 생각하여 채택하였습니다.

`develop`, `release/{version}`, `main`, `hotfix/{issue numb}`, `feature/{issue numb}` 브랜치로 나뉘어 집니다.

![image](https://github.com/user-attachments/assets/71323211-e659-49c5-8396-ec15702f067a)

# 머지전략
- `develop` <- `feature/{issue numb}`: Squash and Merge
- `release/{version}` <- `develop` : Create a Merge Commit
- `main` <- `release/{version}` : Create a Merge Commit