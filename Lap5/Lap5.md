# Hướng dẫn từng bước làm Lab 5 - Đồng bộ hóa tiến trình, tiểu trình

> MSSV kết thúc bằng **51** → LIMIT ở bài 1 = 51 + 10 = **61**
> (điều kiện: `sells <= products <= sells + 61`)

---

## Bước 1: Mở Terminal

Tìm biểu tượng Terminal trong danh sách ứng dụng (thường có hình `>_`), hoặc bấm:

```
Ctrl + Alt + T
```

---

## Bước 2: Kiểm tra và cài gcc (nếu chưa có)

```bash
gcc --version
```

- Nếu hiện ra số phiên bản → đã có, qua Bước 3.
- Nếu báo `command not found`, cài bằng:

```bash
sudo apt update
sudo apt install gcc -y
```

(Gõ mật khẩu khi được hỏi — mật khẩu sẽ không hiện chữ trên màn hình, đó là bình thường.)

---

## Bước 3: Tạo thư mục làm việc

```bash
mkdir -p ~/lab5
cd ~/lab5
```

Từ giờ, mỗi lần mở Terminal để tiếp tục làm bài, luôn nhớ `cd ~/lab5` trước.

---

## Bước 4: Tạo từng file `.c` bằng nano

Với **mỗi bài**, lặp lại đúng 3 hành động:

1. Mở file bằng nano: `nano tên_file.c`
2. Dán code (Ctrl+Shift+V hoặc chuột phải → Paste)
3. Lưu và thoát: `Ctrl + O` → `Enter` → `Ctrl + X`

### 4.1. Bài 1 — `bai1.c`

```bash
nano bai1.c
```

Dán:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <semaphore.h>
#include <pthread.h>

#define LIMIT 61
#define SO_LAN 30

int sells = 0;
int products = 0;

sem_t sem_empty;
sem_t sem_full;

void *processA(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        sem_wait(&sem_full);
        sells++;
        printf("[A - BAN HANG ] sells = %-4d products = %-4d\n", sells, products);
        sem_post(&sem_empty);
        usleep((rand() % 100) * 1000);
    }
    return NULL;
}

void *processB(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        sem_wait(&sem_empty);
        products++;
        printf("[B - TAO HANG ] sells = %-4d products = %-4d\n", sells, products);
        sem_post(&sem_full);
        usleep((rand() % 100) * 1000);
    }
    return NULL;
}

int main() {
    pthread_t tA, tB;
    sem_init(&sem_empty, 0, LIMIT);
    sem_init(&sem_full, 0, 0);
    printf("Dieu kien can dam bao: sells <= products <= sells + %d\n\n", LIMIT);
    pthread_create(&tA, NULL, processA, NULL);
    pthread_create(&tB, NULL, processB, NULL);
    pthread_join(tA, NULL);
    pthread_join(tB, NULL);
    printf("\nKet qua cuoi: sells = %d, products = %d\n", sells, products);
    sem_destroy(&sem_empty);
    sem_destroy(&sem_full);
    return 0;
}
```

### 4.2. Bài 2 (chưa đồng bộ) — `bai2_no_sync.c`

```bash
nano bai2_no_sync.c
```

Dán:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <pthread.h>
#include <time.h>

#define N 1000000
#define SO_LAN 200000

int a[N];
int count = 0;

void *producer(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        int value = rand() % 1000;
        a[count] = value;
        count++;
    }
    return NULL;
}

void *consumer(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        if (count > 0) {
            int value = a[count - 1];
            count--;
        }
    }
    return NULL;
}

int main() {
    srand(time(NULL));
    pthread_t p1, p2;
    pthread_create(&p1, NULL, producer, NULL);
    pthread_create(&p2, NULL, consumer, NULL);
    pthread_join(p1, NULL);
    pthread_join(p2, NULL);
    printf("KET QUA CUOI CUNG (CHUA DONG BO): count = %d\n", count);
    printf("(Ve ly thuyet neu chay tuan tu, so lan them = so lan lay => count phai = 0)\n");
    printf("Neu count != 0 hoac chuong trinh bi crash/segfault => chung to co RACE CONDITION.\n");
    return 0;
}
```

### 4.3. Bài 2 (đã đồng bộ) — `bai2_sync.c`

```bash
nano bai2_sync.c
```

Dán:

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <pthread.h>
#include <semaphore.h>
#include <time.h>

#define N 1000000
#define SO_LAN 200000

int a[N];
int count = 0;
sem_t mutex;

void *producer(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        int value = rand() % 1000;
        sem_wait(&mutex);
        a[count] = value;
        count++;
        sem_post(&mutex);
    }
    return NULL;
}

void *consumer(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        sem_wait(&mutex);
        if (count > 0) {
            int value = a[count - 1];
            count--;
            (void)value;
        }
        sem_post(&mutex);
    }
    return NULL;
}

int main() {
    srand(time(NULL));
    pthread_t p1, p2;
    sem_init(&mutex, 0, 1);
    pthread_create(&p1, NULL, producer, NULL);
    pthread_create(&p2, NULL, consumer, NULL);
    pthread_join(p1, NULL);
    pthread_join(p2, NULL);
    printf("KET QUA CUOI CUNG (DA DONG BO): count = %d\n", count);
    printf("=> count co the khac 0 (vi consumer chi lay duoc khi count>0,\n");
    printf("   con phu thuoc toc do 2 thread), NHUNG khong con bi mat du lieu/\n");
    printf("   sai lech bat thuong hay crash nhu ban chua dong bo - do da co mutex\n");
    printf("   bao ve vung tranh chap (critical section).\n");
    sem_destroy(&mutex);
    return 0;
}
```

### 4.4. Bài 3 (chưa đồng bộ) — `bai3.c`

```bash
nano bai3.c
```

Dán:

```c
#include <stdio.h>
#include <pthread.h>
#include <sched.h>

#define SO_LAN 200001

volatile int x = 0;
long dem_bat_thuong = 0;

void *processA(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        int temp = x;
        sched_yield();
        temp = temp + 1;
        if (temp == 20) temp = 0;
        sched_yield();
        x = temp;
        if (x < 0 || x > 19) __sync_fetch_and_add(&dem_bat_thuong, 1);
    }
    return NULL;
}

void *processB(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        int temp = x;
        sched_yield();
        temp = temp + 1;
        if (temp == 20) temp = 0;
        sched_yield();
        x = temp;
        if (x < 0 || x > 19) __sync_fetch_and_add(&dem_bat_thuong, 1);
    }
    return NULL;
}

int main() {
    pthread_t tA, tB;
    pthread_create(&tA, NULL, processA, NULL);
    pthread_create(&tB, NULL, processB, NULL);
    pthread_join(tA, NULL);
    pthread_join(tB, NULL);

    long tong_lan_tang = 2L * SO_LAN;
    int ky_vong = tong_lan_tang % 20;

    printf("Gia tri x cuoi cung (THUC TE)              : %d\n", x);
    printf("Gia tri x ky vong neu KHONG co race (TUAN TU): %d\n", ky_vong);
    printf("So lan quan sat duoc x vuot ra ngoai khoang [0,19]: %ld\n", dem_bat_thuong);

    if (dem_bat_thuong > 0 || x != ky_vong) {
        printf("\n=> CO RACE CONDITION xay ra!\n");
        printf("   'x = x + 1' khong phai thao tac nguyen tu (gom 3 buoc: doc - tinh - ghi).\n");
        printf("   Khi 2 thread xen ke nhau giua cac buoc nay, mot so lan tang bi 'MAT'\n");
        printf("   (lost update): ca 2 cung doc chung 1 gia tri cu, roi ghi de len nhau,\n");
        printf("   nen ket qua cuoi khong khop voi ket qua neu chay tuan tu hoan toan.\n");
    } else {
        printf("\n=> Lan chay nay tinh co khong bat duoc sai lech (hiem gap), hay chay lai.\n");
    }
    return 0;
}
```

### 4.5. Bài 4 (đã đồng bộ bằng mutex) — `bai4.c`

```bash
nano bai4.c
```

Dán:

```c
#include <stdio.h>
#include <pthread.h>
#include <sched.h>

#define SO_LAN 200001

volatile int x = 0;
pthread_mutex_t mutex;

void *processA(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        pthread_mutex_lock(&mutex);
        int temp = x;
        sched_yield();
        temp = temp + 1;
        if (temp == 20) temp = 0;
        sched_yield();
        x = temp;
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

void *processB(void *arg) {
    for (int i = 0; i < SO_LAN; i++) {
        pthread_mutex_lock(&mutex);
        int temp = x;
        sched_yield();
        temp = temp + 1;
        if (temp == 20) temp = 0;
        sched_yield();
        x = temp;
        pthread_mutex_unlock(&mutex);
    }
    return NULL;
}

int main() {
    pthread_t tA, tB;
    pthread_mutex_init(&mutex, NULL);
    pthread_create(&tA, NULL, processA, NULL);
    pthread_create(&tB, NULL, processB, NULL);
    pthread_join(tA, NULL);
    pthread_join(tB, NULL);

    long tong_lan_tang = 2L * SO_LAN;
    int ky_vong = tong_lan_tang % 20;

    printf("Gia tri x cuoi cung (THUC TE)               : %d\n", x);
    printf("Gia tri x ky vong neu chay TUAN TU hoan hao : %d\n", ky_vong);

    if (x == ky_vong)
        printf("\n=> KHOP! Nho co mutex bao ve critical section, khong con lost update,\n"
               "   ket qua luon dung bang gia tri ly thuyet du chay bao nhieu lan.\n");
    else
        printf("\n=> Khong khop (khong nen xay ra neu mutex hoat dong dung).\n");

    pthread_mutex_destroy(&mutex);
    return 0;
}
```

### 4.6. Bài tập ôn tập — `bai_on_tap.c`

```bash
nano bai_on_tap.c
```

Dán:

```c
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>

double x1 = 2, x2 = 3, x3 = 4, x4 = 5, x5 = 6, x6 = 7;
double w, v, y, z, ans;

sem_t sem_a_to_e;
sem_t sem_a_to_f;
sem_t sem_b_to_c;
sem_t sem_b_to_d;
sem_t sem_c_to_e;
sem_t sem_d_to_f;
sem_t sem_e_to_g;
sem_t sem_f_to_g;

void *lenh_a(void *arg) {
    w = x1 * x2;
    printf("(a) da tinh xong: w = %.2f\n", w);
    sem_post(&sem_a_to_e);
    sem_post(&sem_a_to_f);
    return NULL;
}

void *lenh_b(void *arg) {
    v = x3 * x4;
    printf("(b) da tinh xong: v = %.2f\n", v);
    sem_post(&sem_b_to_c);
    sem_post(&sem_b_to_d);
    return NULL;
}

void *lenh_c(void *arg) {
    sem_wait(&sem_b_to_c);
    y = v * x5;
    printf("(c) da tinh xong: y = %.2f\n", y);
    sem_post(&sem_c_to_e);
    return NULL;
}

void *lenh_d(void *arg) {
    sem_wait(&sem_b_to_d);
    z = v * x6;
    printf("(d) da tinh xong: z = %.2f\n", z);
    sem_post(&sem_d_to_f);
    return NULL;
}

void *lenh_e(void *arg) {
    sem_wait(&sem_a_to_e);
    sem_wait(&sem_c_to_e);
    y = w * y;
    printf("(e) da tinh xong: y = %.2f\n", y);
    sem_post(&sem_e_to_g);
    return NULL;
}

void *lenh_f(void *arg) {
    sem_wait(&sem_a_to_f);
    sem_wait(&sem_d_to_f);
    z = w * z;
    printf("(f) da tinh xong: z = %.2f\n", z);
    sem_post(&sem_f_to_g);
    return NULL;
}

void *lenh_g(void *arg) {
    sem_wait(&sem_e_to_g);
    sem_wait(&sem_f_to_g);
    ans = y + z;
    printf("(g) da tinh xong: ans = %.2f\n", ans);
    return NULL;
}

int main() {
    pthread_t ta, tb, tc, td, te, tf, tg;

    sem_init(&sem_a_to_e, 0, 0);
    sem_init(&sem_a_to_f, 0, 0);
    sem_init(&sem_b_to_c, 0, 0);
    sem_init(&sem_b_to_d, 0, 0);
    sem_init(&sem_c_to_e, 0, 0);
    sem_init(&sem_d_to_f, 0, 0);
    sem_init(&sem_e_to_g, 0, 0);
    sem_init(&sem_f_to_g, 0, 0);

    pthread_create(&tg, NULL, lenh_g, NULL);
    pthread_create(&tf, NULL, lenh_f, NULL);
    pthread_create(&te, NULL, lenh_e, NULL);
    pthread_create(&td, NULL, lenh_d, NULL);
    pthread_create(&tc, NULL, lenh_c, NULL);
    pthread_create(&tb, NULL, lenh_b, NULL);
    pthread_create(&ta, NULL, lenh_a, NULL);

    pthread_join(ta, NULL);
    pthread_join(tb, NULL);
    pthread_join(tc, NULL);
    pthread_join(td, NULL);
    pthread_join(te, NULL);
    pthread_join(tf, NULL);
    pthread_join(tg, NULL);

    printf("\nKet qua cuoi cung: ans = %.2f\n", ans);
    printf("(Kiem tra lai bang tay: w=%.2f v=%.2f => y=w*(v*x5)=%.2f, z=w*(v*x6)=%.2f, ans=%.2f)\n",
           x1*x2, x3*x4, (x1*x2)*((x3*x4)*x5), (x1*x2)*((x3*x4)*x6),
           (x1*x2)*((x3*x4)*x5) + (x1*x2)*((x3*x4)*x6));

    sem_destroy(&sem_a_to_e);
    sem_destroy(&sem_a_to_f);
    sem_destroy(&sem_b_to_c);
    sem_destroy(&sem_b_to_d);
    sem_destroy(&sem_c_to_e);
    sem_destroy(&sem_d_to_f);
    sem_destroy(&sem_e_to_g);
    sem_destroy(&sem_f_to_g);
    return 0;
}
```

---

## Bước 5: Kiểm tra đã tạo đủ 6 file

```bash
ls
```

Phải thấy đủ: `bai1.c`, `bai2_no_sync.c`, `bai2_sync.c`, `bai3.c`, `bai4.c`, `bai_on_tap.c`

---

## Bước 6: Biên dịch tất cả

```bash
gcc -o bai1 bai1.c -lpthread -lrt
gcc -O0 -o bai2_no_sync bai2_no_sync.c -lpthread -lrt
gcc -O0 -o bai2_sync bai2_sync.c -lpthread -lrt
gcc -O0 -o bai3 bai3.c -lpthread
gcc -O0 -o bai4 bai4.c -lpthread
gcc -o bai_on_tap bai_on_tap.c -lpthread -lrt
```

Nếu không có dòng báo lỗi nào hiện ra sau mỗi lệnh → biên dịch thành công.

---

## Bước 7: Chạy từng bài và quan sát kết quả

```bash
./bai1
```
→ Xem `sells` luôn nhỏ hơn hoặc bằng `products`, và `products` không vượt quá `sells + 61`.

```bash
./bai2_no_sync
./bai2_no_sync
./bai2_no_sync
```
→ Chạy 3 lần liên tiếp, thấy `count` khác nhau mỗi lần → đó là race condition (lỗi khi chưa đồng bộ).

```bash
./bai2_sync
```
→ Không còn bị lỗi/crash, có mutex bảo vệ vùng tranh chấp.

```bash
./bai3
./bai3
```
→ Thấy giá trị `x` thực tế không khớp với giá trị lý thuyết → chứng minh có race condition (lost update).

```bash
./bai4
```
→ Giá trị `x` luôn khớp với giá trị lý thuyết → mutex đã sửa lỗi.

```bash
./bai_on_tap
```
→ Xem `ans` được tính đúng theo thứ tự phụ thuộc (a)→(g), dù các dòng in ra không theo thứ tự cố định.

---
