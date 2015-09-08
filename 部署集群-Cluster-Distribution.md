# 1. 准备二进制程序和配置
   编译完成后，将output文件夹和sandbox文件夹拷贝到部署文件夹，假设为ins.

# 2. 编辑配置文件
   编辑`ins/sandbox/ins.flag`, 假设我们需要部署在`ww1.abc.com, ww2.abc.com, ww3.abc.com, ww4.abc.com, ww5.abc.com`这五个机器上，假设统一使用4000端口，配置如下:  
   --cluster_members=ww1.abc.com:4000,ww2.abc.com:4000,ww3.abc.com:4000,ww4.abc.com:4000,ww5.abc.com:4000    
   --ins_data_dir=/home/ins/data #此处为数据保存路径  
   --ins_binlog_dir=/home/ins/binlog  #此处为同步日志保存路径

# 3. 将程序和配置部署到目标机器 （用rsync或scp)

# 4. 启动脚本
   cd ~/ins/sandbox && sh ./start_one.sh $server_id  
   此处的$server_id 对应于在cluster_members配置中的位置，比如`1`就代表`ww1.abc.com:4000`, `2`就代表`ww2.abc.com:4000`  
   比如，我们启动`ww2.abc.com`上的节点，先ssh上去，进入sandbox目录，执行：`./start_one.sh 2`即可。

# 5. 检查集群状态
   在任意节点的sandbox目录，输入: `./show_cluster.sh`, 或者先进入交互式界面：`./ins_shell.sh`, 然后输入`show`.

