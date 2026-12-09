=== "day"

    Use the day partition for most batch jobs. This is the default if you don't specify one with `--partition`.

    **Request Defaults**

    Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

    ``` text
    --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
    ```

    **Job Limits**

    Jobs submitted to the day partition are subject to the following limits:

    |Limit|Value|
    |---|---|
    |Maximum job time limit|`1-00:00:00`|
    |Maximum CPUs per group|`512`|
    |Maximum memory per group|`6000G`|
    |Maximum CPUs per user|`256`|
    |Maximum memory per user|`3000G`|

    **Available Compute Nodes**

    Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

    |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
    |---|---|---|---|---|
    |24|8358|64|983|icelake, avx512, 8358, nogpu, bigtmp, common|

=== "devel"

    Use the devel partition to jobs with which you need ongoing interaction. For example, exploratory analyses or debugging compilation.

    **Request Defaults**

    Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

    ``` text
    --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
    ```

    **Job Limits**

    Jobs submitted to the devel partition are subject to the following limits:

    |Limit|Value|
    |---|---|
    |Maximum job time limit|`06:00:00`|
    |Maximum CPUs per user|`4`|
    |Maximum memory per user|`32G`|
    |Maximum submitted jobs per user|`1`|

    **Available Compute Nodes**

    Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

    |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
    |---|---|---|---|---|
    |2|8358|64|983|icelake, avx512, 8358, nogpu, bigtmp, common|

=== "week"

    Use the week partition for jobs that need a longer runtime than day allows.

    **Request Defaults**

    Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

    ``` text
    --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
    ```

    **Job Limits**

    Jobs submitted to the week partition are subject to the following limits:

    |Limit|Value|
    |---|---|
    |Maximum job time limit|`7-00:00:00`|
    |Maximum CPUs per group|`192`|
    |Maximum memory per group|`2949G`|
    |Maximum CPUs per user|`192`|
    |Maximum memory per user|`2949G`|

    **Available Compute Nodes**

    Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

    |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
    |---|---|---|---|---|
    |14|8358|64|983|icelake, avx512, 8358, nogpu, bigtmp, common|

=== "gpu"

    Use the gpu partition for jobs that make use of GPUs. You must [request GPUs explicitly](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) with the `--gpus` option in order to use them. For example, `--gpus=gtx1080ti:2` would request 2 GeForce GTX 1080Ti GPUs per node.

    **Request Defaults**

    Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

    ``` text
    --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
    ```

    !!! warning "GPU jobs need GPUs!"
        Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
    **Job Limits**

    Jobs submitted to the gpu partition are subject to the following limits:

    |Limit|Value|
    |---|---|
    |Maximum job time limit|`2-00:00:00`|
    |Maximum GPUs per group|`24`|
    |Maximum GPUs per user|`12`|

    **Available Compute Nodes**

    Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

    |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
    |---|---|---|---|---|---|---|---|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, common, a100, a100-80g|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, gpu, bigtmp, common, doubleprecision, a100, a100-80g|

=== "gpu_devel"

    Use the gpu_devel partition to debug jobs that make use of GPUs, or to develop GPU-enabled code.

    **Request Defaults**

    Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

    ``` text
    --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
    ```

    !!! warning "GPU jobs need GPUs!"
        Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
    **Job Limits**

    Jobs submitted to the gpu_devel partition are subject to the following limits:

    |Limit|Value|
    |---|---|
    |Maximum job time limit|`06:00:00`|
    |Maximum CPUs per user|`10`|
    |Maximum GPUs per user|`2`|
    |Maximum submitted jobs per user|`2`|

    **Available Compute Nodes**

    Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

    |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
    |---|---|---|---|---|---|---|---|
    |1|8358|64|984|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, common, a100, a100-80g|

=== "scavenge"

    Use the scavenge partition to run preemptable jobs on more resources than normally allowed. For more information about scavenge, see the [Scavenge documentation](/clusters-at-yale/job-scheduling/scavenge).

    **Request Defaults**

    Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

    ``` text
    --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
    ```

    !!! warning "GPU jobs need GPUs!"
        Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
    **Job Limits**

    Jobs submitted to the scavenge partition are subject to the following limits:

    |Limit|Value|
    |---|---|
    |Maximum job time limit|`1-00:00:00`|
    |Maximum CPUs per user|`1000`|
    |Maximum memory per user|`20000G`|

    **Available Compute Nodes**

    Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

    |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
    |---|---|---|---|---|---|---|---|
    |48|8362|64|479||||icelake, avx512, 8362, nogpu, standard, pi|
    |1|8358|64|1007|a5000|8|24|icelake, avx512, 8358, doubleprecision, bigtmp, pi, a5000|
    |5|6326|32|206|a5000|4|24|icelake, avx512, 6326, doubleprecision, a5000, common|
    |2|6326|32|984|a100|4|80|icelake, avx512, 6326, doubleprecision, pi, a100, a100-80g|
    |40|8358|64|983||||icelake, avx512, 8358, nogpu, bigtmp, common|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, common, a100, a100-80g|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, pi, a100, a100-80g|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, gpu, bigtmp, common, doubleprecision, a100, a100-80g|
    |1|8358|64|984|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, common, a100, a100-80g|
    |4|6346|32|1991||||icelake, avx512, 6346, nogpu, pi|
    |4|6326|32|479|a5000|4|24|icelake, avx512, 6326, doubleprecision, a5000, pi|
    |1|8358|64|1007|l40s|8|48|icelake, avx512, 8358, doubleprecision, pi, bigtmp, l40s, |
    |4|6346|32|3960||||icelake, avx512, 6346, nogpu, bigtmp, common|
    |39|6240|36|180||||cascadelake, avx512, 6240, nogpu, bigtmp, standard, pi|
    |1|6240|36|163||||cascadelake, avx512, 6240, nogpu, bigtmp, standard, pi|
    |3|6240|36|1486||||cascadelake, avx512, 6240, nogpu, pi, bigtmp, oldest|
    |1|6240|36|352|v100|4|16|cascadelake, avx512, 6240, pi, oldest, v100|
    |1|6132|28|730||||skylake, avx512, 6132, nogpu, standard, bigtmp, pi|
    |2|6132|28|163||||skylake, avx512, 6132, nogpu, standard, bigtmp, pi|
    |2|5122|8|163|rtx2080|4|8|skylake, avx512, 5122, singleprecision, pi, rtx2080|

=== "scavenge_gpu"

    Use the scavenge_gpu partition to run preemptable jobs on more GPU resources than normally allowed. For more information about scavenge, see the [Scavenge documentation](/clusters-at-yale/job-scheduling/scavenge).

    **Request Defaults**

    Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

    ``` text
    --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
    ```

    !!! warning "GPU jobs need GPUs!"
        Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
    **Job Limits**

    Jobs submitted to the scavenge_gpu partition are subject to the following limits:

    |Limit|Value|
    |---|---|
    |Maximum job time limit|`1-00:00:00`|
    |Maximum GPUs per group|`100`|
    |Maximum GPUs per user|`64`|

    **Available Compute Nodes**

    Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

    |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
    |---|---|---|---|---|---|---|---|
    |1|8358|64|1007|a5000|8|24|icelake, avx512, 8358, doubleprecision, bigtmp, pi, a5000|
    |5|6326|32|206|a5000|4|24|icelake, avx512, 6326, doubleprecision, a5000, common|
    |2|6326|32|984|a100|4|80|icelake, avx512, 6326, doubleprecision, pi, a100, a100-80g|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, common, a100, a100-80g|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, pi, a100, a100-80g|
    |1|8358|64|983|a100|4|80|icelake, avx512, 8358, gpu, bigtmp, common, doubleprecision, a100, a100-80g|
    |1|8358|64|984|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, common, a100, a100-80g|
    |4|6326|32|479|a5000|4|24|icelake, avx512, 6326, doubleprecision, a5000, pi|
    |1|8358|64|1007|l40s|8|48|icelake, avx512, 8358, doubleprecision, pi, bigtmp, l40s, |
    |1|6240|36|352|v100|4|16|cascadelake, avx512, 6240, pi, oldest, v100|
    |2|5122|8|163|rtx2080|4|8|skylake, avx512, 5122, singleprecision, pi, rtx2080|

### Private Partitions
With few exceptions, jobs submitted to private partitions are not considered when calculating your group's [Fairshare](/clusters-at-yale/job-scheduling/fairshare/). Your group can purchase additional hardware for private use, which we will make available as a `pi_groupname` partition. These nodes are purchased by you, but supported and administered by us. After vendor support expires, we retire compute nodes. Compute nodes can range from $10K to upwards of $50K depending on your requirements. If you are interested in purchasing nodes for your group, please [contact us](/#get-help).

??? summary "PI Partitions (click to expand)"
    === "pi_cryoem"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=1-00:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        !!! warning "GPU jobs need GPUs!"
            Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
        **Job Limits**

        Jobs submitted to the pi_cryoem partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`4-00:00:00`|
        |Maximum CPUs per user|`32`|
        |Maximum GPUs per user|`12`|
        |Maximum running jobs per user|`2`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
        |---|---|---|---|---|---|---|---|
        |7|6326|32|206|a5000|4|24|icelake, avx512, 6326, doubleprecision, a5000, common|

    === "pi_falcone"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        !!! warning "GPU jobs need GPUs!"
            Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
        **Job Limits**

        Jobs submitted to the pi_falcone partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
        |---|---|---|---|---|---|---|---|
        |1|6240|36|163||||cascadelake, avx512, 6240, nogpu, bigtmp, standard, pi|
        |1|6240|36|1486||||cascadelake, avx512, 6240, nogpu, pi, bigtmp, oldest|
        |1|6240|36|352|v100|4|16|cascadelake, avx512, 6240, pi, oldest, v100|

    === "pi_gerstein"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the pi_gerstein partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |1|6132|28|730|skylake, avx512, 6132, nogpu, standard, bigtmp, pi|
        |2|6132|28|163|skylake, avx512, 6132, nogpu, standard, bigtmp, pi|

    === "pi_gerstein_gpu"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        !!! warning "GPU jobs need GPUs!"
            Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
        **Job Limits**

        Jobs submitted to the pi_gerstein_gpu partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
        |---|---|---|---|---|---|---|---|
        |1|8358|64|983|a100|4|80|icelake, avx512, 8358, doubleprecision, bigtmp, pi, a100, a100-80g|

    === "pi_hall"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        !!! warning "GPU jobs need GPUs!"
            Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
        **Job Limits**

        Jobs submitted to the pi_hall partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`28-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
        |---|---|---|---|---|---|---|---|
        |2|6326|32|984|a100|4|80|icelake, avx512, 6326, doubleprecision, pi, a100, a100-80g|
        |39|6240|36|180||||cascadelake, avx512, 6240, nogpu, bigtmp, standard, pi|

    === "pi_hall_bigmem"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the pi_hall_bigmem partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`28-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |2|6240|36|1486|cascadelake, avx512, 6240, nogpu, pi, bigtmp, oldest|

    === "pi_jetz"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the pi_jetz partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |2|8358|64|1991|icelake, avx512, 8358, nogpu, bigtmp, pi|

    === "pi_ohern"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the pi_ohern partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |4|8358|64|984|icelake, avx512, 8358, nogpu, bigtmp, pi|

    === "pi_reinisch"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        !!! warning "GPU jobs need GPUs!"
            Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
        **Job Limits**

        Jobs submitted to the pi_reinisch partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
        |---|---|---|---|---|---|---|---|
        |2|5122|8|163|rtx2080|4|8|skylake, avx512, 5122, singleprecision, pi, rtx2080|

    === "pi_sestan"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the pi_sestan partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |2|8358|64|1991|icelake, avx512, 8358, nogpu, bigtmp, pi|

    === "pi_tsang"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the pi_tsang partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |4|8358|64|983|icelake, avx512, 8358, nogpu, bigtmp, pi|

    === "pi_yong_xiong"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        !!! warning "GPU jobs need GPUs!"
            Jobs submitted to this partition  do not request a GPU by default. You must request one with the [`--gpus`](/clusters-at-yale/job-scheduling/resource-requests/#request-gpus) option.
        **Job Limits**

        Jobs submitted to the pi_yong_xiong partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`7-00:00:00`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|GPU Type|GPUs/Node|vRAM/GPU (GB)|Node Features|
        |---|---|---|---|---|---|---|---|
        |1|8358|64|1007|a5000|8|24|icelake, avx512, 8358, doubleprecision, bigtmp, pi, a5000|
        |4|6326|32|479|a5000|4|24|icelake, avx512, 6326, doubleprecision, a5000, pi|
        |1|8358|64|1007|l40s|8|48|icelake, avx512, 8358, doubleprecision, pi, bigtmp, l40s, |

### YCGA Partitions
The following partitions are intended for projects related to the [Yale Center for 
Genome Analysis](http://ycga.yale.edu/). Please do not use these partitions for other projects. Access is granted on a group basis. If you need access to these partitions, please [contact us](/#get-help) to get approved and added.

??? summary "YCGA Partitions (click to expand)"
    === "ycga"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the ycga partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`2-00:00:00`|
        |Maximum CPUs per group|`1024`|
        |Maximum memory per group|`3934G`|
        |Maximum CPUs per user|`256`|
        |Maximum memory per user|`1916G`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |40|8362|64|479|icelake, avx512, 8362, nogpu, standard, pi|

    === "ycga_admins"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |2|8362|64|479|icelake, avx512, 8362, nogpu, standard, pi|

    === "ycga_bigmem"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the ycga_bigmem partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`4-00:00:00`|
        |Maximum CPUs per user|`64`|
        |Maximum memory per user|`1991G`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |4|6346|32|1991|icelake, avx512, 6346, nogpu, pi|

    === "ycga_long"

        **Request Defaults**

        Unless specified, your jobs will run with the following options to `salloc` and `sbatch` options for this partition.

        ``` text
        --time=01:00:00 --nodes=1 --ntasks=1 --cpus-per-task=1 --mem-per-cpu=5120
        ```

        **Job Limits**

        Jobs submitted to the ycga_long partition are subject to the following limits:

        |Limit|Value|
        |---|---|
        |Maximum job time limit|`14-00:00:00`|
        |Maximum CPUs per group|`64`|
        |Maximum memory per group|`479G`|
        |Maximum CPUs per user|`32`|
        |Maximum memory per user|`239G`|

        **Available Compute Nodes**

        Requests for `--cpus-per-task` and `--mem` can't exceed what is available on a single compute node.

        |Count|CPU Type|CPUs/Node|Memory/Node (GiB)|Node Features|
        |---|---|---|---|---|
        |6|8362|64|479|icelake, avx512, 8362, nogpu, standard, pi|

