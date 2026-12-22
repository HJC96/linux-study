# 리눅스 스터디

리눅스를 쓰면서 몰랐거나 자꾸 헷갈린 것만 모은 노트다. 쿠버네티스 노드를 다루다 막힌 내용이 많다.

- [찾기·거르기·자르기](#찾기거르기자르기)
- [서비스와 로그](#서비스와-로그)
- [포트와 연결](#포트와-연결)
- [셸이 해석하는 것](#셸이-해석하는-것)
- [소유자와 그룹](#소유자와-그룹)
- [/etc와 /var](#etc와-var)
- [vim·less에서 찾기](#vimless에서-찾기)
- [틀렸던 명령](#틀렸던-명령)

## 찾기·거르기·자르기

내용으로 줄을 고르면 `grep`, 이름으로 파일을 찾으면 `find`, 칸을 자르면 `cut`, 글자를 바꾸면 `tr`이다.

| 명령 | 하는 일 |
| --- | --- |
| `grep -rl "글자" /경로` | 글자가 든 **파일 이름**만 출력 |
| `grep -rn "글자" /경로` | 파일 이름, 줄 번호, 내용까지 출력 |
| `grep -v "글자"` | 글자가 든 줄을 **빼고** 출력 |
| `grep -Ei "error\|fail"` | 둘 중 하나라도 든 줄 출력. `-E`는 `\|`를 '또는'으로 읽고, `-i`는 대소문자를 무시한다 |
| `find / -name server.xml 2>/dev/null` | 이름으로 파일 찾기. `2>/dev/null`은 권한 에러를 숨긴다 |
| `cut -d' ' -f1` | 공백을 기준으로 자른 첫 칸 |
| `tr ' ' '\n'` | 공백을 줄바꿈으로 바꾸기 |
| `tr -d ' '` | 공백 지우기 |

**`cut`은 이어진 공백을 하나로 보지 않는다.** 공백이 여러 칸이면 `-f2`가 빈 칸이 된다. 먼저 `tr -s ' '`로 줄이거나 `awk`를 쓴다.

```bash
echo "a   b" | cut -d' ' -f2               # 빈 줄
echo "a   b" | tr -s ' ' | cut -d' ' -f2   # b
echo "a   b" | awk '{print $2}'            # b
```

**`tr`은 단어가 아니라 글자를 하나씩 바꾼다.** `tr 'abc' 'xyz'`는 a를 x로, b를 y로, c를 z로 바꾼다. 단어를 바꾸려면 `sed 's/abc/xyz/g'`를 쓴다. 파일 이름도 받지 않으므로 `tr ' ' '\n' < a.txt`처럼 넣는다.

**프로그램 설치 위치는 실행 명령에 나온다.** `ps -ef | grep tomcat`의 결과에서 `-Dcatalina.home=` 뒤가 톰캣 경로다.

## 서비스와 로그

| 명령 | 하는 일 |
| --- | --- |
| `systemctl status kubelet` | 서비스 상태 보기 |
| `journalctl -u kubelet` | 서비스 하나의 로그 보기 |
| `journalctl -u kubelet -f` | 새 로그를 실시간으로 보기 |
| `journalctl -u kubelet -n 50` | 최근 50줄 |
| `journalctl -u kubelet --since "10 min ago"` | 최근 10분 |
| `tail -n +1 -f a.log` | 파일을 첫 줄부터 보고, 새로 쌓이는 줄도 계속 보기 |

**`active (running)`은 프로세스가 떠 있다는 뜻일 뿐이다.** 제대로 동작하는지는 `journalctl`로 확인한다.

**`kill`해도 다른 PID로 살아나면** 서비스 관리자가 다시 띄우는 것이다. `systemctl stop mariadb`처럼 서비스를 멈춘다.

**컨테이너 로그는 `journalctl -u kubelet`에 없다.** `kubectl logs`로 보고, API 서버가 죽어 `kubectl`이 안 되면 노드에서 `crictl`을 쓴다.

```bash
crictl ps -a        # 멈춘 컨테이너까지 보기
crictl logs <ID>    # 컨테이너가 재시작하면 ID가 바뀐다
```

## 포트와 연결

| 알고 싶은 것 | 명령 |
| --- | --- |
| 이 서버에서 어떤 포트가 열려 있나 | `sudo ss -tlnp` |
| 저 서버의 포트에 연결되나 | `nc -zv 주소 포트` 또는 `telnet 주소 포트` |
| 저 서버까지 닿기는 하나 | `ping 주소` |

`ss -tlnp`는 TCP(`-t`), 연결을 기다리는 것만(`-l`), 포트를 숫자로(`-n`), 프로세스까지(`-p`)다. 다른 계정의 프로세스 이름은 root여야 보인다.

**방화벽이 열렸는지는 `ping`으로 알 수 없다.** `ping`은 포트를 보지 않고, `ping`만 막아 둔 서버도 있다.

**연결 실패는 메시지로 나눠 본다.** `Connection refused`는 거절 응답이 온 것이라 그 포트에 떠 있는 프로그램이 없는 경우가 많다. 시간 초과는 응답이 없는 것이라 방화벽부터 의심한다.

**1024번보다 낮은 포트는 기본 설정에서 일반 계정이 열 수 없다.** 앱을 80번으로 띄우면 `Permission denied`가 난다. `sudo`로 띄우거나 8080 같은 포트를 쓴다.

## 셸이 해석하는 것

`;`, `|`, `>`, `*`, `$변수`는 명령이 아니라 **셸**이 처리한다. 쿠버네티스의 `command:`처럼 셸 없이 바로 실행하는 곳에서는 `sh -c`로 감싸야 동작한다.

```yaml
command: ['sh', '-c', 'while true; do date >> /tmp/a.log; sleep 1; done']
```

**여러 줄을 한 줄로 합칠 때는** 줄바꿈 자리에 `;`를 넣는다. `do`와 `then` 바로 뒤에는 넣지 않는다.

```bash
while true; do date >> a.log; sleep 1; done
```

**작은따옴표 안의 `$변수`는 지금 셸이 건드리지 않는다.** 컨테이너 안의 값을 볼 때는 작은따옴표를 쓴다.

```bash
kubectl exec 파드 -- sh -c 'echo $HOME'   # 컨테이너의 HOME
kubectl exec 파드 -- sh -c "echo $HOME"   # 내 컴퓨터의 HOME
```

**`export`하지 않은 변수는 다른 프로그램이 못 읽는다.** `echo $KUBECONFIG`에 값이 나와도 `kubectl`은 모를 수 있다. `env | grep KUBECONFIG`에 나와야 넘어간 것이다.

**`~/.bashrc`를 고쳐도 지금 셸에는 적용되지 않는다.** `source ~/.bashrc`를 실행하거나 터미널을 새로 연다.

**별명은 `alias 별명='원래 명령'` 순서다.** 잘못 만들었으면 `unalias 별명`으로 지운다. `\kubectl`처럼 `\`를 붙이면 별명을 무시하고 실행한다.

**화면에도 보고 파일에도 남기려면** `명령 | tee 파일`을 쓴다. `>`만 쓰면 화면에 안 나온다.

## 소유자와 그룹

| 명령 | 하는 일 | 필요한 권한 |
| --- | --- | --- |
| `chown tomcat:tomcat 파일` | 소유자와 그룹 바꾸기 | root |
| `chgrp 그룹 파일` | 그룹만 바꾸기 | 파일 소유자이고 그 그룹에 속해 있으면 root가 아니어도 된다 |

- 폴더 안까지 모두 바꾸려면 `-R`을 붙인다.
- `invalid user`는 그런 계정이 없다는 뜻이다. `id tomcat`으로 확인한다.
- 폴더에 못 들어가면 `ls -ld 폴더`의 소유자·그룹·권한을 `id`로 나온 내 계정과 비교한다.
- `chmod 754`의 숫자는 소유자, 그룹, 나머지 순서다. 읽기 4, 쓰기 2, 실행 1을 더한다.

## /etc와 /var

사람이 고치는 설정은 `/etc`, 프로그램이 만들고 쌓는 데이터는 `/var`에 있다.

| 경로 | 들어 있는 것 | 쿠버네티스 예 |
| --- | --- | --- |
| `/etc` | 설정 파일 | `/etc/kubernetes/manifests` |
| `/var/lib` | 프로그램이 갱신하는 데이터 | `/var/lib/etcd` |
| `/var/log` | 로그 | `/var/log/pods` |
| `/run` | 실행 중에만 있는 소켓 등 | `/run/containerd/containerd.sock` |
| `/opt` | 따로 넣은 프로그램 | `/opt/cni/bin` |

**예외: `/var/lib/kubelet/config.yaml`은 설정 파일인데 `/var`에 있다.** kubeadm이 만들어 두는 파일이라서다. 직접 고쳤다면 `systemctl restart kubelet`을 해야 적용된다.

## vim·less에서 찾기

`/검색어`를 치고 `Enter`를 누른다. `n`은 다음, `N`은 이전 결과다. `man`에서도 같다.

`vim`에서 `/`가 든 글자를 찾을 때는 앞에 `\`를 붙인다. `/manage/init`은 `/\/manage\/init`으로 찾는다.

## 틀렸던 명령

### `;`를 빠뜨림

```bash
echo "Log entry" >> app.log sleep 5    # 틀림
echo "Log entry" >> app.log; sleep 5   # 맞음
```

`sleep 5`까지 `echo`의 인자가 된다. 파일에 `Log entry sleep 5`가 적히고 쉬지도 않는다.

### `sh -c`를 빠뜨림

```yaml
command: ['mkdir /var/CKA', 'nslookup 이름 > /var/CKA/결과']                    # 틀림
command: ['sh', '-c', 'mkdir -p /var/CKA; nslookup 이름 > /var/CKA/결과']       # 맞음
```

`mkdir /var/CKA` 전체를 프로그램 이름 하나로 찾는다. 셸이 없으니 `>`도 동작하지 않는다.

### `-c`의 `-`를 빠뜨림

```yaml
command: ['sh', 'c', '명령들']    # 틀림
command: ['sh', '-c', '명령들']   # 맞음
```

`c`라는 스크립트 파일을 열려다 실패한다. `Exit Code: 2`로 끝나면 이것도 의심한다.

### 큰따옴표 안에 큰따옴표를 씀

```yaml
command: ["sh", "-c", "echo "Log entry""]   # 틀림
command: ['sh', '-c', 'echo "Log entry"']   # 맞음
```

안쪽 큰따옴표에서 문자열이 끝나 YAML 에러가 난다.

### `base64` 결과가 여러 줄로 나옴

```bash
cat user.csr | base64      # 틀림: 76자마다 줄이 바뀐다
base64 -w 0 user.csr       # 맞음: 한 줄로 나온다
```

줄이 바뀐 값은 CSR YAML의 `request:`에 그대로 넣을 수 없다. `-w`가 없는 환경에서는 `base64 < user.csr | tr -d '\n'`을 쓴다.

### `systemctl`의 동작과 서비스를 잘못 씀

```bash
systemctl ps                # 틀림: ps라는 동작이 없다
systemctl restart           # 틀림: 서비스 이름이 없다
systemctl status kubelet    # 맞음
systemctl restart kubelet   # 맞음
```

순서는 `systemctl 동작 서비스`다.

### `cd`에 `*`를 썼는데 여러 폴더가 맞음

```bash
cd /var/log/pods/kube-system_kube-apiserver-*      # too many arguments
ls -d /var/log/pods/kube-system_kube-apiserver-*   # 이름을 보고 하나만 골라 cd
```

`*`는 셸이 먼저 펼친다. 맞는 폴더가 둘 이상이면 `cd`에 인자가 여러 개 들어간다.
