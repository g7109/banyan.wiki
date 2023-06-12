# Building and Running Banyan Queries

## System Requirements

### OS
Linux only(preferably ubuntu 18.04)，windows and macOS are not supported.
### GCC version
gcc7 or gcc8 for ubuntu 18.04, gcc9 or gcc11 for ubuntu 22.04 other versions of gcc will cause some compilation problems

## Build the project

### (A) Install clang
Download [clang-8.0.0 pre-built binaries] and install it under /usr/local
```shell
wget http://releases.llvm.org/8.0.0/clang+llvm-8.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz
tar xvJf clang+llvm-8.0.0-x86_64-linux-gnu-ubuntu-18.04.tar.xz
mv clang+llvm-8.0.0-x86_64-linux-gnu-ubuntu-18.04 clang-8.0.0
sudo mv clang-8.0.0 /usr/local
```
Open ~/.profile and add the following scripts:
```shell
export PATH=/usr/local/clang-8.0.0/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/clang-8.0.0/lib:$LD_LIBRARY_PATH
```
Source the ~/.profile file:
```shell
source ~/.profile
```

### (B) Install Berkeley DB
1. Download source code from Oracle
   http://www.oracle.com/technology/products/berkeley-db/db/index.html
   The original package name is V997917-01.zip, saved a copy under
   db-18.1.40.zip

2. Unzip and build
```shell
unzip db-18.1.40.zip
cd build_unix
# Change default installation directory to /usr/local
# And tell it to generate C++ header files and library
../dist/configure --prefix=/usr/local --enable-cxx
make && make install
```

If the following error occures:
```
cp: cannot stat 'bdb-sql': No such file or directory
cp: cannot stat 'gsg_db': No such file or directory
Makefile:1307: recipe for target 'install_docs' failed
make: *** [install_docs] Error 1
```

The reason why the error occures seems to be a official bug that these two directories are missing in the db-18.1.40.
There seems to be two solutions.
One is to create two empty directories by
```shell
mkdir db-18.1.40/docs/bdb-sql db-18.1.40/docs/gsg_db_server
```

The other solution is to copy the missing directories from 18.1.32 into 18.1.40.
Download db-18.1.32.tar.gz from https://download.oracle.com/otn/berkeley-db/db-18.1.32.tar.gz
```shell
tar -xzvf db-18.1.32.tar.gz
tar -xzvf db-18.1.40.tar.gz
cp -rp db-18.1.32/docs/bdb-sql db-18.1.40/docs/
cp -rp db-18.1.32/docs/gsg_db_server db-18.1.40/docs/
```

If the following error occures:
```
cp: cannot create regular file '/usr/local/include/db.h': Permission denied
chmod: cannot access '/usr/local/include/db.h': No such file or directory
cp: cannot create regular file '/usr/local/include/db_cxx.h': Permission denied
chmod: cannot access '/usr/local/include/db_cxx.h': No such file or directory
Makefile:1229: recipe for target 'install_include' failed
make: *** [install_include] Error 1
```

```shell
sudo make install
```

To make sure the libraries take effect.
```shell
sudo ldconfig -v
```

### (C) Configure and build
```shell
# enter the code source dir
cd banyan
# install dependencies
sudo ./install-dependencies.sh
# configure
./configure.py --mode=release --cook fmt --compiler={g++-7, g++-8}  --c++-dialect="gnu++17" \
  --libclang-path=/usr/local/clang-8.0.0/lib --without-tests --without-demos

# build
ninja -C build/release
``` 

Some changes for Ubuntu 22.04.
1. configure
```shell
# Add banyan's hwloc to cook
# Change compiler to g++-9
# Add cflags to disable g++-9's errors
./configure.py --mode=release --cook "fmt hwloc" \
  --compiler=g++-9  --c++-dialect="gnu++17" \
  --cflags="-Wno-error -Wno-missing-attributes" \
  --libclang-path=/usr/local/clang-8.0.0/lib --without-tests --without-demos
```

2. build
```shell
# Add -j4 or something alike to restrict the concurrency. WSL2 Ubuntu i
# may kill g++ due to OOM. Can use the command 'dmest' to verify it.
ninja -C build/release -j4
```

The build may fail with error like: 
```
OSError: libtinfo.so.5:cannot open shared object file: No such file or directory
```

The solution is:
```shell
apt install libncurses5
```

The build may fail with errors like:
```
~/banyan/apps/banyan_gqs/generated/q6_op_1x0_loopOut.act.autogen.cc:19:6: error: no declaration matcher 'void i_q6_op_1x0_loopOut::process(int&&)'
    19 | void i_q6_op_1x0_loopOut::process(int &&data) {
       |      ^~~~~~~~~~~~~~~~~~~
```

To fix it, run the following code after changing the path to your own
```shell
cd actor-codegen-tool && python3 actor_codegen.py --libclang-dir=/usr/local/clang-8.0.0/lib --project-dir=/home/liyw/banyan/apps/banyan_gqs --actor-mod-dir="." --sysactor-include=/home/liyw/banyan/include --user-include=/home/liyw/banyan/apps/banyan_gqs
```

Then, try to run ninja again.


## Prepare the dataset
Since the data set of ldbc100 is too large, we only provide the ldbc1 dataset used in the experiments
```shell
cd banyan
cd apps/banyan_gqs/berkeley_db/db_data/ldbc1/
wget https://graphscope.oss-cn-beijing.aliyuncs.com/vldb/ldbc1_data.zip
unzip ldbc1_data.zip
mv ldbc1_data/* ./
rm ldbc1_data.zip
rm -r ldbc1_data/
```

## Run Queries

### Basic running options
```
-c{x}             # run with number of 'x' cores. (e.g. -c4)

-m{x}g            # limit the running memory within 'x' GB. (e.g. -m10g)

-dataset={d}      # use the dataset 'd', you should use 'ldbc1' here.

-batch-size={bs}  # set the data batch size of 'bs' between query operators.
                  # the default value is 64.

-param-num={pn}   # set the number of query parameters to be 'pn' when
                  # running queries, for ldbc ic query, 'pn' should <= 50, for
                  # cq queries, 'pn' should <= 10.
                  
-exec-epoch={ep}  # set the number of epochs a query will be run 
```

### Run ldbc ic queries
Enter the build dir:
```shell
cd banyan
cd build/release/apps/banyan_gqs
```
Run an ldbc ic query:
```shell
./run_ic_{id} -c{cores} -m{memory}g -dataset=ldbc1 -param-num=50 -exec-epoch={epochs}
```

If -m gives too less memory, the program will report fatal error.
```shell
# It works on Ubuntu 22.04
./run_ic_3 -c 2 -dataset=ldbc1 -param-num=10 -exec-epoch=1
```

### Run cq queries
cq specific running options:
```
-cq-max-si={x}                # set the max number of concurrent scope instances for
                              # each scope operator to be 'x', the default value is 10.

-cq-limit-n={n}               # set the query result limit number to be 'n' (if a
                              # query has a limit(n) operator), the default value is 10.

--cq-close-limit-cancel       # turn off the early cancellation of limit(n) operator,
                              # by default this option is set to be turned on.
                                    
--cq-close-branch-cancel      # turn off the early cancellation in a where branch,
                              # by default this option is set to be turned on.
                            
-cq-query-policy={p}          # set the scheduling policy at query level, 'p' should be
                              # one of {fifo, dfs, bfs}, the default policy is fifo.
                            
-cq-loop-policy={p}           # set the scheduling policy for loop scopes, the default
                              # policy is fifo.

-cq-loop-instance-policy={p}  # set the scheduling policy for loop scope instances,
                              # the default policy is fifo.
                             
-cq-where-policy={p}          # set the scheduling policy for where scopes, the default
                              # policy is fifo.

-cq-where-branch-policy={p}   # set the scheduling policy for where scope instances, the
                              # default policy is fifo.
```

The CQ benchmark has 6 cq queries. For cq_3, cq_4, cq_5 and cq_6, we implemented two versions 
(banyan and timely) for comparison. E.g., cq_4 (see run_cq_4) is the scoped-dataflow version 
implemented using banyan (with scoped turned on), while cq_4x (see run_cq_4x) is the timely-dataflow 
version implemented using banyan without scopes.

Run a cq query:
```shell
# enter the built dir:
cd banyan
cd build/release/apps/banyan_gqs
# run
./run_cq_{id{x}} -c{cores} -m{memory}g -dataset=ldbc1 -param-num=10 -exec-epoch={epochs} { cq options ... }
```
