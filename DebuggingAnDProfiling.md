Debugging <br>
1. The following pseudocode implements merge sort but contains a bug. Implement it in a language of your choice, then use a debugger to fix the bug. <br>
Pseudocode written in Rust (with bug fixed) <br>

``` rust
fn main() {
    let out = merge_sort([3, 1, 4, 1, 5, 9, 2, 6].to_vec());
    println!("{:?}", out);
}
fn merge_sort(arr: Vec<i32>)-> Vec<i32> {
   if arr.len() <= 1 {
       return arr.to_vec();
   }
   let middle = arr.len() / 2;
   let left = merge_sort(arr[..middle].to_vec());
   let right = merge_sort(arr[middle..].to_vec());
   merge(left,right)
}

fn merge(left: Vec<i32>, right: Vec<i32>) -> Vec<i32> {
    let mut result = Vec::with_capacity(left.len() + right.len());
    let mut i = 0;
    let mut j = 0;
    while i < left.len() && j < right.len() {
        if left[i] <= right[j] {
            result.push(left[i]);
            i += 1;
        }
        else{
            result.push(right[j]);
            j += 1;
        }
    }

    while i < left.len() {
        result.push(left[i]);
        i += 1;
    }
    while j < right.len() {
        result.push(right[j]);
        j += 1;
    }

    result
}
```
I used RustRover's built-in debug tool to put a breakpoint on the first if statement and traced the values of i and j as well as left and right <br>
<img width="1549" height="968" alt="image" src="https://github.com/user-attachments/assets/87d7e8f7-d54a-4839-a430-73c06395b7cf" /> <br>
2.Compile with gcc -g corruption.c -o corruption and run it.Set a watchpoint on students[1].id and use reverse-continue after the corruption to find exactly which line of code overwrote it. <br>
<img width="796" height="492" alt="image" src="https://github.com/user-attachments/assets/77229ad3-ada9-4693-a6e5-ac7b6014aac9" /> ,br>
3. Debug a memory error with AddressSanitizer. What bug does ASan find? Fix the issue it identifies. <br>
<img width="780" height="43" alt="image" src="https://github.com/user-attachments/assets/548917b3-fb43-4aff-8512-3c6aa5d20cc0" />
<img width="514" height="75" alt="image" src="https://github.com/user-attachments/assets/3a956ee4-4b0d-4dbe-a061-0d7516f96a1c" />
4. Use strace to trace the system calls made by a command like ls -l. What system calls is it making? Try tracing a more complex program and see what files it opens. <br>
<img width="1147" height="729" alt="image" src="https://github.com/user-attachments/assets/afae99e7-dd07-45c3-aa94-129d4e2152b6" />
ls -l primarily makes system calls to load dynamic libraries, open directories, read directory entries, get file status, and write output. <br>
Using strace on a more complex program such as cat causes it to open dynamic linker files like etc/ld.so.cache and then load required shared libraries such as libc.so.6, libpthread.so.0 and so on. <br>
5. Use an LLM to help debug a cryptic error message. <br>
I used an LLM to debug an error message I got from running strace cat with no arguments. <br>
<img width="768" height="548" alt="image" src="https://github.com/user-attachments/assets/2a89d659-d0be-41a8-b342-ee804fe1ce70" /> <br>
Profiling
1. Use perf stat to get basic performance statistics for a program of your choice. What do the different counters mean? <br>
The counters represent total time spent, time spent executing user code, and time spent in the kernel on behalf of this process. <br>
<img width="1073" height="354" alt="image" src="https://github.com/user-attachments/assets/31f6965c-ed98-45c8-bd3f-b7d96e422f45" /> <br>
2. Try generating a flame graph using the flamegraph scripts. <br>
<img width="1201" height="135" alt="image" src="https://github.com/user-attachments/assets/0f7387c2-31f9-4e15-bf38-134a7b6cc772" /> <br>
3. Use hyperfine to benchmark two different implementations of the same task <br>
<img width="1147" height="293" alt="image" src="https://github.com/user-attachments/assets/c6021b95-438e-4b32-ba47-bb6850c190d5" />
4.Use htop to monitor your system while running a resource-intensive program. Try using taskset to limit which CPUs a process can use: taskset --cpu-list 0,2 stress -c 3. Why doesn’t stress use three CPUs? <br>
<img width="1336" height="668" alt="image" src="https://github.com/user-attachments/assets/2fbfe011-b82b-42f9-bc28-6b43c6311e7a" /> <br>
Stress doesn't use 3 CPUs as taskset --cpu-list 0,2 stress -c 3 only gives the process CPU 0 and CPU 2.
5. On a separate terminal run ss -tlnp | grep 4444 to find the process. Terminate it with kill <PID>.<br>
<img width="1547" height="99" alt="image" src="https://github.com/user-attachments/assets/caa468cf-bc8e-4d66-b053-1474732924d4" /> <br>










