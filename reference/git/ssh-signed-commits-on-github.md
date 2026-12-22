---
title: Git SSH 서명으로 GitHub Verified 커밋 만들기 — push 인증과 서명 키를 가른다
type: reference
tags: [git, github, ci, security]
status: verified
created: 2026-12-22
updated: 2026-12-22
verified: |
  1차 출처(2026-12-22): GitHub SSH signing key·commit verification 공식 문서, gh CLI 및 git-config 설명.
  1차 직접 실행(2026-12-22): HTTPS gh 로그인과 credential helper, 전용 Ed25519 서명 공개키 등록, git -S 커밋 및 allowed signers 로컬 확인 후 작업 갈래 push. 두 공개 레포 실제 커밋에서 원격 verification.verified=true, reason=valid 확인.
  일시 실행 환경 HOME 읽기 전용 및 OS 키 저장소 없음: 사용자 전용 보호된 설정 디렉터리로 대체하고 환경 재생성 뒤 인증·개인키가 남지 않음을 확인. 장기 키 관리·다른 인증 제공자·조직 SSO 미확인.
sources:
  - https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key
  - https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification
  - https://docs.github.com/en/rest/users/ssh-signing-keys
  - https://docs.github.com/en/rest/commits/commits#get-a-commit
  - https://cli.github.com/manual/gh_auth_login
  - https://cli.github.com/manual/gh_auth_setup-git
  - https://cli.github.com/manual/gh_auth_refresh
  - https://cli.github.com/manual/gh_ssh-key_add
  - https://git-scm.com/docs/git-config
---

# Git SSH 서명으로 GitHub Verified 커밋 만들기

## 요약
HTTPS push 권한과 커밋의 검증 가능한 서명은 별개다. GitHub CLI로 인증하고 SSH 공개키를 **Signing Key** 용도로 등록한다. Git 2.34 이상에서 SSH 서명을 켜고 GitHub에 실제로 올라간 SHA의 검증 값을 확인한다.

## 본문

### 인증과 서명의 두 축
- 인증: 저장소 읽기/쓰기 권한. HTTPS는 `gh auth login --hostname github.com --git-protocol https --web` 후 `gh auth setup-git --hostname github.com`으로 credential helper를 연결한다. 인증만으로 암호학적 서명은 생기지 않는다.
- SSH 서명: 커밋 객체에 로컬 개인키로 서명한다. HTTPS push용 토큰과 별개다. 별도 전용 키가 관리하기 쉽다. 인증 공개키 등록은 Signing Key 등록을 대체하지 못한다.

### 새 전용 서명 키(이미 쓰는 키가 있으면 재사용)
```sh
key="$HOME/.ssh/id_ed25519_signing"
# 위 경로에 키가 없는 경우만; 암호구(passphrase)는 안전하게 별도 관리
ssh-keygen -t ed25519 -f "$key" -C 'commit signing'
# ssh-agent가 없는 세션이면 먼저 시작(이미 있으면 생략)
# eval "$(ssh-agent -s)"
ssh-add "$key"
# 로그인한 계정·저장소 쓰기 권한 확인 후 공개키만 등록
gh ssh-key add "$key.pub" --type signing --title 'commit signing'
git config --local gpg.format ssh
git config --local user.signingkey "$key.pub"
git config --local commit.gpgsign true
```
공개키 경로로 서명할 때 대응 개인키가 ssh-agent 등으로 접근 가능해야 한다. 기존 키를 덮어쓰거나 개인키를 웹에 올리지 않는다. 권한 부족 시 계정 소유자의 승인 후 `gh auth refresh --hostname github.com --scopes write:ssh_signing_key`로 필요한 범위만 추가하거나 웹의 Signing Key 등록을 사용한다.

### 로컬 검증 → 원격 SHA 검증
로컬 검증에는 신뢰할 공개키와 principal을 적은 allowed signers 파일(레포 밖, 보호된 로컬 파일)이 필요하다.
```sh
# 기존 파일은 덮어쓰지 말고 해당 항목 확인/추가
# 각 줄: principal ssh-ed25519 AAAA... (실제 공개키)
git config --local gpg.ssh.allowedSignersFile "$HOME/.ssh/allowed_signers"
git commit -S -m 'Describe the change'
git verify-commit HEAD
branch='your-approved-feature-branch'
git push origin "HEAD:refs/heads/$branch"
sha=$(git rev-parse HEAD)
gh api "repos/OWNER/REPO/commits/$sha" --jq '.commit.verification | {verified,reason}'
```
원격의 verified: true와 reason: valid를 확인한다. 로컬 확인만으로 GitHub에 등록된 키인지는 알 수 없다. 올라간 정확한 SHA와 대상 갈래를 확인하며 기존 PR 커밋을 강제로 다시 쓰지 않는다. 로컬에서 신뢰할 공개키를 모르는 것과 서명 자체가 없는 것은 다르다.

### 로컬 서명 키 없이 GitHub에서 서명하기
1. 열린 PR의 head SHA로 별도 검증 브랜치를 만든다. 쓰기 권한이 있는 기존 `gh` 인증으로 `gh api graphql`에서 [createCommitOnBranch](https://docs.github.com/en/graphql/reference/mutations#createcommitonbranch)를 호출한다. 검증 브랜치를 지정하고 `expectedHeadOid`에 그 SHA를, `fileChanges.additions`에 경로와 수정 후 파일 전체(Base64)를 넣는다.
2. 반환된 SHA로 [REST 커밋 조회](https://docs.github.com/en/rest/commits/commits#get-a-commit)에서 `commit.verification.verified == true`와 `reason == "valid"`를 확인한다. 부모가 기존 head 하나이고 전체 트리가 로컬에서 의도한 변경과 일치하는지 확인한 뒤 KB 검사와 검증 브랜치 CI 통과를 기다린다.
3. PR이 여전히 열려 있고 head가 그대로일 때만 `git push origin <검증한-SHA>:refs/heads/<PR-브랜치>`로 fast-forward한다. PR head와 최신 PR CI의 SHA가 모두 검증한 SHA인지, CI가 통과했는지 확인한다.

KB에서 [ae3f538](https://github.com/AimenJoe/KB/commit/ae3f538420a005e7fe8fe4d1c8b4f1a1caa31bae)의 GitHub 서명과 [검증 브랜치 CI](https://github.com/AimenJoe/KB/actions/runs/51176037104)·[PR CI](https://github.com/AimenJoe/KB/actions/runs/51176126894) 통과를 확인했다. 새 Cloud 인스턴스에서도 인증이 유지되는지는 미검증이다.

## 왜?
커밋의 내용·작성 정보·부모가 바뀌면 SHA와 서명이 달라진다. 원격 API로 파일을 쓰는 것과 로컬에서 키로 서명한 실제 Git 객체를 push하는 것을 구분한다. Verified는 코드 품질 검사 통과나 권한 위임의 증명이 아니다.

## 함정
- user.name/user.email 정보와 개인 서명 키는 다르다. 자신의 연결 계정·검증된 이메일(개인 이메일 공개를 피할 때 계정이 제공하는 noreply 주소)을 쓰고 남의 신원을 승인 없이 흉내 내지 않는다.
- 일시 실행 환경의 파일은 사라질 수 있다. GH_CONFIG_DIR/GIT_CONFIG_GLOBAL로 사용자 전용 쓰기 가능 위치를 선택할 수 있으나 안전한 지속 저장소가 없으면 다시 인증/키 구성이 필요하다. gh auth login이 OS 보안 저장소 없이 파일에 토큰을 저장할 때 접근 권한을 제한한다. 공유 폴더·레포·로그·첨부에는 키와 토큰을 남기지 않는다. 더 이상 쓸 수 없는 임시 키와 권한은 계정 소유자와 관리한다.
- 인증과 키 등록의 권한을 분리한다. 토큰, 비밀키, 일회용 인증 코드를 KB에 넣지 않는다.

## 관련 노트
- [브랜치 히스토리를 바꿀 때](../../guides/rewrite-branch-history-replace-files.md)
- [공개 배포 파이프라인 지키기](../../guides/protect-deploy-pipeline-in-public-repo.md)
