---
name: agent-remote-control
description: Hand off an authorized Mac screen task to its owner using an existing private Tailscale remote-control pilot. Use when a human must take over the GUI, not for autonomous remote login or bypassing approval.
---

# Agent Remote Control

맥 화면을 조작하던 에이전트가 승인된 작업 중 사람의 직접 조작이 필요할 때 사용한다.

1. 어떤 작업이 멈췄고 어떤 입력이 필요한지 설명할 수 있어야 한다. 앱에 자체 인계 기능이 있거나 승인 단계가 요구되면 우선 적용한다. 이 스킬은 별도 승인이나 신뢰 경계의 대체 수단이 아니다.
2. 자기 에이전트가 진행 중인 GUI 조작을 중단하고 후속 입력이 예약되어 있지 않음을 확인한다. 다른 사용자나 에이전트의 제어가 끝났는지 확인할 수 없으면 임시 링크를 열지 말고 운영자에게 확인을 요청한다.
3. 승인된 기기와 검증된 소유자 비공개 채널에서만 [운영 안내](references/operator-setup.md)에 따라 링크를 발급하거나 운영자에게 발급을 요청한다. 임시 링크, 정확한 만료 시간, 개입할 이유 및 완료 후 알려줄 내용을 한 번에 보낸다.
4. 사용자가 브라우저에서 ‘제어 시작’을 누르고 VNC 암호를 직접 입력한다. 암호를 읽거나 대신 입력하거나 저장하거나 채팅으로 요청하지 않는다.
5. 사용자가 작업 완료를 명시하고 제어 세션이 닫혔음을 확인할 때까지 화면 조작을 재개하지 않는다. 탭 닫기, 만료, 연결 끊김은 완료가 아니다. 실패하면 반복해서 링크를 발급하지 않는다. 다음 시도는 원인을 좁히고 사용자의 새 요청이나 확인을 받은 뒤 진행한다.

공개 터널, 포트포워딩, 다른 세션의 강제 종료, 임의 호스트 접속 및 인증 약화는 이 스킬의 범위 밖이다. 고정된 내부 VNC 대상과 기존 Tailscale/RustDesk 설정을 유지한다.
