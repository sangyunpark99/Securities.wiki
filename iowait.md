## 들어가며
CPU 사용률 그래프를 보면 iowait라는 항목이 있다. 이름만 보면 CPU가 디스크를 기다린 시간 같고, 그래서 iowait가 높으면 디스크가 느리다고 읽기 쉽다.
그런데 리눅스 매뉴얼은 이 값을 믿을 수 없다고 경고한다. 이 글에서는 iowait가 실제로 무엇을 세는지, 왜 디스크 상태를 보는 지표로 쓰면 안 되는지 정리해보자.

## CPU 시간은 어떻게 나뉘나

리눅스는 CPU가 무엇을 했는지를 몇 가지 칸으로 나눠서 센다. `/proc/stat` 파일에서 읽을 수 있고, 모니터링 도구의 CPU 사용률도 이 값으로 계산한다.

- **user** : 프로그램이 자기 코드를 실행한 시간
- **system** : 커널이 일한 시간 (시스템 콜 처리 등)
- **steal** : 가상 머신에서, 같은 물리 서버의 다른 VM 때문에 CPU를 받지 못한 시간
- **idle** : 할 일이 없어서 논 시간
- **iowait** : 이 글의 주제

CPU 사용률을 `100 - idle` 로 계산하면 iowait도 사용으로 함께 세어진다.

## CPU는 I/O를 기다리지 않는다

스레드가 디스크에 쓰기를 요청하면, 그 스레드는 디스크가 끝났다고 답할 때까지 멈춘다. 이때 CPU는 그 스레드를 같이 기다리지 않는다.

1. 스케줄러가 CPU에 실행할 수 있는 다른 스레드를 올림
2. 실행할 스레드가 하나도 없으면 CPU는 놂
<img width="1000" height="399" alt="image" src="https://github.com/user-attachments/assets/1a700033-5141-4719-8aa9-9dad1933b87e" />


[proc_stat(5) 매뉴얼](https://man7.org/linux/man-pages/man5/proc_stat.5.html)도 같은 말을 한다. CPU는 I/O가 끝나기를 기다리지 않고, iowait는 어떤 작업이 I/O를 기다리는 시간이며, 미처리 I/O 때문에 CPU가 유휴 상태가 되면 그 CPU에는 다른 작업이 스케줄된다.

## iowait는 노는 시간의 한 종류다

커널은 CPU가 논 시간을 셀 때, 그 순간 디스크를 기다리는 스레드가 있었는지에 따라 두 칸으로 나눠 담는다. `kernel/sched/cputime.c` 의 `account_idle_time()` 이다.

```c
void account_idle_time(u64 cputime)          // 노는 시간이 들어옴
{
    if (atomic_read(&rq->nr_iowait) > 0)      // 디스크를 기다리는 스레드가 있으면
        cpustat[CPUTIME_IOWAIT] += cputime;   //   iowait에 더함
    else
        cpustat[CPUTIME_IDLE] += cputime;     //   없으면 idle에 더함
}
```

```
CPU가 노는 시간
├─ 디스크를 기다리는 스레드가 있음 → iowait
└─ 디스크를 기다리는 스레드도 없음  → idle
```

즉, iowait는 **CPU가 실행할 스레드가 없어서 논 시간 중에서, 디스크를 기다리는 스레드가 있었던 시간** 이다.

흔히 보이는 설명인 CPU가 처리할 작업이 있는데도 I/O를 기다리느라 논 시간은 오해를 부르기 쉽다. 지금 실행할 수 있는 작업이 있으면 CPU는 놀지 않고 그 작업을 실행한다. 처리할 작업이 있다는 말은 I/O가 끝나야 실행할 수 있는 작업이라는 뜻으로 읽어야 한다.

## 그래서 디스크 지표로 믿을 수 없다

iowait는 노는 시간 안에서만 세어진다. 그래서 **다른 스레드가 CPU를 많이 쓰면, 디스크 대기는 그대로여도 iowait가 줄어든다.**

<img width="900" height="356" alt="image" src="https://github.com/user-attachments/assets/3f97fec9-8bfc-469f-a380-22238e9f83ad" />


디스크를 기다리는 스레드는 똑같이 있는데, CPU가 놀 틈이 줄었으니 iowait로 셀 시간도 줄었다. iowait가 줄었다고 디스크가 편해진 것이 아니다.

## 디스크를 보려면

디스크가 느린지, 바쁜지는 CPU 쪽이 아니라 디스크 쪽 숫자를 봐야 한다.

- **쓰기 1회 평균 시간** : 요청 하나가 끝나기까지 걸린 시간이다. 디스크가 느려지면 이 값이 커진다.
- **초당 쓰기 횟수** : 디스크가 얼마나 많은 일을 하는지 보여준다. 이것만으로는 느린지 알 수 없다.
- **디스크 사용률** : 디스크가 요청을 처리하느라 바빴던 시간의 비율이다.

## 더 자세히

- [proc_stat(5) Linux manual page](https://man7.org/linux/man-pages/man5/proc_stat.5.html)
- [kernel/sched/cputime.c](https://sources.debian.org/data/main/l/linux/6.19.6-1/kernel/sched/cputime.c)
- 『Systems Performance』 2판, 6장 CPU와 9장 디스크