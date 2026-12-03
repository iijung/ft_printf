# ft_printf

서식 문자열과 가변 인자를 받아 형식에 맞게 출력하는 `printf`를 직접 구현한 C 정적 라이브러리다.

42 과제로 만들었다. 서식 문자열을 토큰 단위로 자르고, 토큰마다 출력 버퍼를 만들어 채운 뒤 `write`로 내보낸다. 필요한 함수는 되도록 새로 만들지 않고, 앞선 과제에서 만든 `libft`의 함수로 구현했다.

| 항목 | 내용 |
|---|---|
| 유형 | 42 과제 |
| 기간 | 2022.07 ~ 2022.08 |
| 인원 | 개인 |
| 언어 | C, Make |

## 과제 개요

표준 `printf`와 똑같이 동작하는 `ft_printf`를 구현해 `libftprintf.a`로 제출하는 과제다.

- 필수: 변환 `c` `s` `p` `d` `i` `u` `x` `X` `%`를 처리한다.
- 제약: 외부 함수는 `malloc`, `free`, `write`, `va_start`, `va_arg`, `va_copy`, `va_end`만 쓸 수 있다. `libft`는 쓸 수 있다. 표준 `printf`의 출력 버퍼링은 구현하지 않는다. 코드는 norminette 규칙을 지켜야 한다.
- 보너스: 플래그 `-` `0` `.` `#` `+` 공백과 최소 폭을 구현했다. 보너스용 파일을 따로 두지 않았다. 같은 코드가 필수와 보너스를 모두 처리하므로 `make`와 `make bonus`의 결과물이 같다.

42 과제용 테스터인 francinette의 mandatory와 bonus 테스트를 strict 모드까지 통과했다.

## 주요 기능

- 변환 9종(`c` `s` `p` `d` `i` `u` `x` `X` `%`)을 출력한다.
- 플래그 `#` 공백 `0` `+` `-`, 최소 폭, 정밀도를 조합해 처리한다.
- `ft_printf` 외에 `ft_vprintf`, `ft_dprintf`, `ft_vdprintf`를 제공한다. 출력할 fd를 지정하거나 `va_list`를 넘길 수 있다.
- `%s`에 `NULL`이 오면 `(null)`을 출력한다.
- `%c`에 `'\0'`이 와도 한 글자로 출력하고 반환값에 센다.

## 기술 스택

- C, `stdarg.h`의 가변 인자
- `libft` (git submodule)
- GNU Make, `ar`
- norminette, francinette (검증)

## 빌드 및 실행

```bash
git clone --recursive git@github.com:iijung/ft_printf.git
cd ft_printf
make
```

`make`는 `libft`를 먼저 빌드하고, `libft`의 함수까지 담은 `libftprintf.a`를 만든다. `libft` 디렉터리가 비어 있으면 Makefile이 `git submodule update --init`을 실행한다. submodule 주소가 SSH이므로 GitHub에 SSH 키가 등록되어 있어야 한다.

```bash
make clean
make fclean
make re
```

필요한 환경은 `cc`, `make`, `git`이다.

사용 예시는 다음과 같다.

```c
#include "ft_printf.h"

int	main(void)
{
	ft_printf("[%5d] [%-5d] [%05d]\n", 42, 42, 42);
	ft_printf("[%#x] [%.3s] [%+d]\n", 255, "abcdef", 7);
	ft_dprintf(2, "error: %s\n", "message");
	return (0);
}
```

```bash
cc main.c -I. -L. -lftprintf
./a.out
```

```text
[   42] [42   ] [00042]
[0xff] [abc] [+7]
error: message
```

## 아키텍처

```text
서식 문자열
  → ft_make_token   일반 문자열 또는 % 지시자 하나를 잘라 옵션을 해석한다
  → ft_parse_token  인자를 꺼내 출력 버퍼를 만든다
  → write           버퍼를 출력하고 토큰을 해제한다
```

- `ft_printf.c`: 공개 함수 네 개가 있다. `ft_vdprintf`가 위 과정을 서식 문자열 끝까지 반복하고, 나머지 세 함수는 `ft_vdprintf`를 호출한다.
- `ft_make_token.c`: 토큰 하나를 만든다. 플래그, 폭, 정밀도, 변환 문자를 읽어 `t_token`에 저장한다.
- `ft_parse_token.c`: 변환 종류에 따라 출력 버퍼를 만든다.
- `ft_utoa.c`: 부호 없는 정수를 문자열로 바꾼다. 진법을 인자로 받아 10진수와 16진수를 함수 하나로 처리한다.

헤더는 둘로 나눴다. `ft_printf.h`에는 공개 함수 네 개만 있고, 내부 구조체와 함수 선언은 `ft_printf_util.h`에 있다. 라이브러리를 쓰는 쪽에는 내부 구조가 드러나지 않는다.

플래그는 `t_option` enum의 비트로 저장한다. `+`와 공백, `-`와 `0`처럼 함께 적용할 수 없는 플래그는 토큰을 만들 때 한쪽을 지운다. 그래서 출력 단계에서는 플래그 조합을 다시 따지지 않는다.

출력 버퍼는 `make_out` 함수 하나가 만든다. 먼저 최종 폭만큼 버퍼를 할당해 공백으로 채운다. 다음으로 `0`이 들어갈 자리를 `0`으로 채운다. 마지막으로 값을 왼쪽이나 오른쪽에 맞춰 복사한다. 모든 변환이 이 함수를 거치므로 폭, 정렬, `0` 채움 규칙이 한 곳에 있다.

변환 결과를 출력할 때는 문자열 길이를 재지 않고 버퍼 길이를 `write`에 넘긴다. 그래서 `'\0'`이 들어 있는 출력도 예외 처리 없이 나간다.

## 개발 과정

### 2024.06 재사용을 위한 정리
- `ft_dprintf`, `ft_vprintf`, `ft_vdprintf`를 추가했다. `ft_printf`, `ft_vprintf`, `ft_dprintf`는 모두 `ft_vdprintf`를 호출한다.
- 토큰을 연결 리스트에 모으던 방식을 없앴다. 토큰을 하나 만들어 출력하고 바로 해제한다.
- 내부 구조체와 함수 선언을 `ft_printf_util.h`로 옮겼다.
- mac에서 생기는 submodule 빌드 오류와 중첩 submodule 오류를 고쳤다.

이후 과제에서 재사용하려고 정리했다. 토큰은 앞에서부터 한 번씩만 쓰이므로 리스트에 모아 둘 이유가 없었다. 리스트를 없애자 노드 할당과 할당 실패 처리도 필요 없어졌다.

### 2022.12 libft를 submodule로 전환
- 저장소 안에 복사해 둔 `Libft/`를 지우고 [`iijung/libft`](https://github.com/iijung/libft)를 git submodule로 연결했다.
- Makefile이 submodule을 빌드해 `libftprintf.a`에 합치도록 바꿨다.

### 2022.08 토큰 구조로 다시 작성, 보너스 구현
- 기존 세 파일을 지우고 `ft_make_token.c`, `ft_parse_token.c`로 다시 썼다. 먼저 `%c`와 `%s`에서 보너스 테스트를 통과시켰다.
- 문자열 조각 리스트와 옵션 리스트로 나뉘어 있던 것을 토큰 구조체 하나로 합쳤다. 토큰은 입력 조각, 옵션, 출력 버퍼를 함께 가진다.
- 옵션 저장 방식을 구조체에서 enum 비트 플래그로 바꿨다.
- 변환마다 따로 있던 버퍼 생성 코드를 `make_out`으로 합쳤다.
- 16진수 전용 함수 `ft_utoh`를 없애고, `ft_utoa`가 진법을 인자로 받게 했다.
- `%p`에 널 포인터가 오면 ubuntu는 `(nil)`, mac은 `0x0`을 출력한다. mac의 출력에 맞췄다.
- francinette의 mandatory와 bonus 테스트를 strict 모드까지 통과했다.

첫 구현은 변환한 문자열을 그대로 출력했기 때문에 폭과 정렬을 적용할 단계가 없었다. 기존 코드를 고치는 대신, 출력 버퍼를 먼저 만들고 그 안을 채우는 구조로 처음부터 다시 썼다.

norminette는 함수 하나를 25줄, 파일 하나의 함수를 5개로 제한한다. 이 제한 안에서 함수 수를 줄이려고 변환별 버퍼 처리를 `make_out` 하나로 합쳤다. 그러다 보니 `precision` 변수가 정밀도뿐 아니라 `0x` 접두사와 부호가 들어갈 자리까지 뜻하게 되어 코드를 읽기 어려워졌다. 지금 다시 쓴다면 파일을 나눠 가독성을 우선하겠지만, 제약 안에서 중복을 없애는 방법을 찾는 과정은 재미있었다.

새로 구현하는 편이 편했지만, 다른 사람이 설계한 코드의 의도를 파악하는 연습을 하려고 `libft` 위에서만 구현했다. 그때는 `libft`의 설계 의도를 제대로 파악하지 못해 고생했다.

### 2022.07 첫 구현
- 읽기(`ft_read.c`), 해석(`ft_parse.c`), 출력(`ft_write.c`) 세 파일로 나눠 구현했다.
- 서식 문자열을 조각으로 잘라 연결 리스트에 담았다. `ft_lstmap`으로 조각마다 옵션을 해석해 두 번째 리스트를 만들고, 두 리스트를 함께 순회하며 출력했다.
- 부호 없는 정수와 16진수 출력을 위해 `ft_utoa`, `ft_utoh`를 추가했다.
- francinette의 mandatory 테스트를 통과했다.
