# Stress CPU
stress_cpu.sh

`for i in 1 2 3 4; do while : ; do : ; done & done`

Reference: https://superuser.com/questions/443406/how-can-i-produce-high-cpu-load-on-a-linux-server

# Stress Memory
stress_memory.sh

`dd if=/dev/zero of=/var/tmp/test.file bs=1M count=1000
for i in {1..5}; do md5sum /tmp/test.file; done`

Reference: https://gist.github.com/fduran/1870554



memory_stress.sh
```
#!/bin/bash
# Function to allocate memory
memory_stress() {
# Allocate a large array in memory (increase the size for more memory usage)
array=($(for i in $(seq 1 90000000); do echo $RANDOM; done))
}
# Call the memory stress function
memory_stress
```