# Stress CPU
stress_cpu.sh

`for i in 1 2 3 4; do while : ; do : ; done & done`

Reference: https://superuser.com/questions/443406/how-can-i-produce-high-cpu-load-on-a-linux-server

For single service level cpu stress:
cpu_stress.sh
```
#!/bin/bash

# Function to simulate computation-intensive task
simulate_cpu_usage() {
    local limit=100000000000  # Adjust the limit based on your system's capability
    local result=0

    while [ $result -lt $limit ]; do
        result=$((result + 1))
		combined_result=$((result ** 2 + (result / 2) + (result * 3) + (result ** 4) + (result ** 5) + (result ** 6)))
    done

    if [ $result -eq $limit ]; then
        result=0
    fi
}

# Main loop to generate high CPU usage
while true; do
    simulate_cpu_usage
done
```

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