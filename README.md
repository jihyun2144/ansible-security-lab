# ansible-security-lab

RHEL 9 Web/DB 서버에 공통 보안 기준선을 적용하고 실제 상태를 검증하는 Ansible 실습 프로젝트입니다.

## 대상 서버

| 그룹 | 호스트 | IP | 역할 |
|---|---|---|---|
| `web_servers` | `web01` | `192.168.201.11` | Web 및 Ansible 제어 노드 |
| `db_servers` | `db01` | `192.168.201.12` | MySQL DB 서버 |

## 적용 항목

- 보안 관리자 계정과 SSH 공개 키
- 관리망에서만 SSH 접근 허용
- Web 서버 HTTP/HTTPS 허용 및 DB 서버 공개 Web 서비스 차단
- SELinux Enforcing
- 커널 보안 변수
- SSH 보안 정책
- Audit 규칙
- 보안 업데이트

## 준비

```bash
ansible-galaxy collection install -r requirements.yml
ansible-inventory --graph
ansible security_targets -m ping
```

`group_vars/security_targets/vault.yml`은 반드시 Ansible Vault로 암호화한 상태로 보관합니다. Vault 암호 파일은 저장소에 커밋하지 않습니다.

## 문법 검사 및 실행

```bash
ansible-playbook site.yml --syntax-check --ask-vault-pass
ansible-playbook site.yml -K --ask-vault-pass
```

SSH와 방화벽 정책을 변경하므로 기존 관리 세션을 유지한 채 새 터미널에서 SSH 재접속을 확인한 후 세션을 종료합니다.

## 검증

```bash
ansible-playbook verify.yml -K --ask-vault-pass
```
