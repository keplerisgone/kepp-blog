---
title: "맥북에 Omarchy를 깔아보자 (feat. asahi linux)"
date: 2026-12-07T23:23:04+09:00
draft: false
description: ""
categories: ["project"]
tags: ["Omarchy", "Asahi Linux", "Linux"]
ShowToc: true
---

다양한 시행착오를 겪으며 mac에 omarchy를 깔고야 말았다.

사실 깔고 싶었던 이유는 리눅스 노트북을 또 사서 추가 지출이 발생하는 걸 막고자 함이었다.

내 MacBook Air 13인치 M3에 omarchy를 깔아보자.

어떻게 MacBook Air에 omarchy를 깔 수 있었을까? 답은 현재 존재하는 프로젝트인 [asahi linux project](https://asahilinux.org/)에 있었다. 이 프로젝트의 장점 M3 맥북까지는 지원을 한다는 것이다. 덕분에 내 M4 Macmini는 깡통이 되었다. 신속히 M4를 지원해줬으면 좋겠다.

![](image_4.png)

[omarchy installer](https://github.com/omacom/omarchy-mac-installer)를 통해 손쉽게 partition을 자동으로 나누고 omarchy를 설치할 수 있었다. 이걸 누가 생각한 걸까?

시행착오를 시간대 순으로 나열해보자.

## Phase 1. 설치 완료. 그런데 화면이 검다

<!-- 사진이 있다면 설치 완료 화면을 여기에. -->

1. 일단 설치 완료.
2. 전원 키를 꾹 눌러 startup option 진입.
3. omarchy를 선택해 boot 했지만 검은 화면 밖에 나타나지 않음.
4. 다시 MacOS로 돌아가서 문제를 해결하고자 함.

## Phase 2. 검은 화면에서 단서 찾기

5. 일단 화면 밝기 조절 + caps lock 버튼을 눌러봄.
6. 화면 밝기 조절은 동작하지 않지만 caps lock은 동작.
7. 디스플레이쪽 문제인가? (그럼 보통 hyprland 문제일텐데)
8. TTY를 써서 터미널로 진입하려고 했지만 실패 (ctrl + alt + f3 입니다)
9. hyprland나 login manager 문제인가 싶었지만 evidence를 확보할 방법이 없었음.
10. MacOS로 돌아감.
11. `diskutil list`로 omarchy partition이 잘 나누어졌나 확인. 잘 나누어짐.
12. `sysctl hw.model`로 현재 장치가 `Mac15,12`임을 확인함. 별 문제 없잖아.
13. 알고보니 해당 모델에서 커널 실행시 black screen이 나올 수 있다는 사실이 github issue에 있었음. [that github issue](https://github.com/omacom/omarchy-mac/issues/818)

## Phase 3. EFI에서 커널 버전 확인

Boot 옵션을 건드려보면서 문제를 발견하고 충돌이 나는 부분을 우회하고자 함.

14. EFI를 mount 시켜서 뭐가 문제인지 확인해보자.
15. `boot.bin`과 `BOOTAA64.EFI`는 문제가 없었다. 다운로드는 정말 잘 됨 (다운로드가 이상하게 될 리가 없지만)
16. kernel version은 `7.3.0-7-1-ARCH`였다. 사용한 명령어는 다음과 같다.

    ```bash
    strings "/Volumes/EFI - OMARC/EFI/Linux/omarchy_linux-aurora.efi" \
      | grep -m 2 "Linux version"
    ```

## Phase 4. U-Boot 콘솔에 들어가다

17. 어쩌다보니 space를 연타하면 Limine에서 U-Boot console로 들어갈 수 있다는 걸 깨달음
18. 나중에 GPT한테 물어보니 부트 설정을 만져야 들어갈 수 있다고 하더라고
19. 아무튼 `=>` 로 시작하는 프롬프트가 귀여웠다

![](image_3.png)

20. `version`, `printenv`, `nvme`, `bootflow`로 확인해봤는데 역시 커널에 이상이 있거나 omarchy를 인식 못하는 건 아니었다
21. colemak이 안먹혀서 힘들었다
22. `bootflow boot`로 다시 실행했지만 여전히 black screen.

커널에는 확실히 문제가 없고, omarchy를 실행시키는 데 있어서 그래픽적인 부분? 이 문제가 된다는 것을 어렴풋이 알았다. 이걸 어떻게 우회하지?

## Phase 5. Limine이 조용히 죽지 않도록

이제 boot config를 직접적으로 만지는 부분이다.

23. 일단 MacOS로 복귀해서 EFI partition을 다시 mount.
24. 여기서 limine.conf를 만져서 boot 옵션을 바꿀 수 있었다.
25. 라즈베리파이 imager가 생각나서 재밌었다
26. `timeout: 1 quiet: yes`를 `timeout: 30 quiet:no`로 바꾸어서 limine이 '조용히' 죽지 않도록 했다. log를 보여달라고. boot option도 바꿨다.

    ```
    quiet splash loglevel=0 systemd.show_status=false rd.udev.log_level=0 vt.global_cursor_default=0
    ```

    ```
    loglevel=7 systemd.show_status=true rd.udev.log_level=debug
    ```

27. 이 때 기존 config를 backup하는 것을 까먹어 사진으로 찍어놓았다.
28. 다시 omarchy로 재부팅을 시도.
29. 뭔가 엄청 빠르게 올라가는데 터미널을 다시 올릴 수가 없어서 놓치고 말았다.
30. 결국 다시 부팅해서 동영상으로 찍어서 GPT한테 분석해달라고 했다.
31. GPT가 프레임 단위로 분석해주었다.
32. Apple DRM, DCP, RTKit 쪽 문제라는데??
33. 그래서 다음 옵션을 추가해서 부팅해봄. `systemd.unit=multi-user.target`...
34. 여전히 black screen.

<!-- 사진이 있다면 부팅 로그를 찍은 영상에서 읽을 수 있는 프레임을 여기에. -->

## Phase 6. 재설치했더니 커널 버전이 내려갔다

35. 오케이. 이거 나의 힘으로는 우회할 수 없다.
36. 아까 그 github issue에 따르면 이 문제는 kernel version을 9로 올리면 해결되는 문제라 한다.
37. omarchy installer에서 stable말고 edge를 다운받으면 해결되지 않을까?
38. remove 후 reinstall했지만 오히려 kernel이 7.3.0-7-1에서 7.3.0-4-1로 강등... 심지어 black screen 문제는 여전하다.
39. 정답은 7.3.0.aurora9-1을 수동으로 까는 것 밖에 없다.
40. 그 방법은 TTY 뿐이야.

## Phase 7. 속는 셈 치고 TTY

41. booting option에 `nomodeset` 추가. recovery boot를 가능하게 해준다.
42. 여기서 `plymouth.enable=0 init=/bin/bash`와 사투를 한 끝에...
43. LUKS password를 입력하라는 메세지를 발견.

![](image_2.png)

44. colemak과 qwerty와 씨름하다가 입력을 성공.

![](image_1.png)

45. 아무것도 바뀌지 않음...
46. 속는셈 치고 TTY 단축키 눌러봤는데 됨

![](image.png)

```bash
omarchy update
sudo pacman -Syu
```

...로 커널은 업데이트 되고 문제는 해결되었답니다.

![](image_5.png)
