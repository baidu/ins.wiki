## 使用c++ sdk工作

### 1. 初始化Client
    using namespace galaxy::ins::sdk;
    InsSDK* sdk = new InsSDK("abc.com:1234,def.com:1234")
    // 构造函数传入ins集群的若干个member（机器名+端口）, 用逗号分隔。

此外也可以通过sdk中提供的flags解析接口来读取member的信息。在程序运行时可使用--cluster_members来指定集群member的信息，格式同上。

    using namespace galaxy::ins::sdk;
    std::vector<std::string> members;
    InsSDK::ParseFlagFromArgs(argc, argv, &members);
    InsSDK* sdk = new InsSDK(members);

### 2. 随机读
    galaxy::ins::sdk::SDKError err;
    std::string key = "key_123";
    std::string value;
    bool ret = sdk->Get(key, &value, &err));
    // ret == true表示成功读取
    // ret == false表示读取失败或者改key不存在
    // err返回错误码，kOK表示无错误, kNoSuchKey表示key不存在（具体参见ins_sdk.h）。

### 3. 区间扫描
    std::string start_key = "a";
    std::string end_key = "z";
    galaxy::ins::sdk::ScanResult* result = sdk->Scan(start_key, end_key); //不包含end_key
    while (!result->Done()) { // 通过一个流式迭代器读取scan的结果
        assert(result->Error() == galaxy::ins::sdk::kOK);
        std::string value = result->Value(); 
        std::string key = result->Key();
        result->Next();
    } 
### 4. 分布式锁
    galaxy::ins::sdk::SDKError err;
    std::string lock_name = "/ps/se/ac";
    sdk->Lock(lock_name, &err); 
    // Lock会一直阻塞直到抢到锁
    // sdk通过心跳和iNexus集群保持活跃，一旦超过一定时间不汇报心跳(默认6秒)，则该sdk加的锁自动失效，可以被其他client抢得。
    sdk->TryLock(lock_name, &err); // TryLock不会阻塞，如果调用者抢不到锁，就返回false, 用户自己决定重试策略
    sdk->UnLock(lock_name, &err); // UnLock用于解除之前的锁定，特别地，只有同一个sdk才可以解除自己的锁，详见主页的介绍

### 5. Watch数据变更
    // watch支持直接watch一个key，也支持watch 一些key的"父节点".
    galaxy::ins::sdk::SDKError err;
    sdk->Watch("/ps/se/tera/ts", OnChildrenChange, context, &err); 
    // 第二个参数是回调函数，第三个参数是回调函数可以用的用户自定义数据
    sdk->Watch("/ps/se/tera/master_lock", OnLockChange, context, &err);

### 6. 用户操作
    // 用户用于隔离数据，提供namespace服务和做接入权限控制。详见主页
    galaxy::ins::sdk::SDKError err;
    sdk->Register("username", "password"); // 注册一个新用户
    sdk->Login("username", "password"); // 以username用户的身份登录
    // 此处进行一些操作，这些操作与其他登录用户以及非登录用户均是隔离的
    sdk->Logout(); // 登出该用户，返回未登录状态。在登录其他用户前需要先登出

### 7. 集群状态
    // 集群信息定义可以在ins_sdk.h中找到
    std::vector<galaxy::ins::sdk::ClusterNodeInfo> cluster_info;
    sdk->ShowCluster(&cluster_info);
    // 此时集群节点信息已经存于vector中，可以通过迭代的方式获取并打印
    // 特别地，若要打印当前节点的角色，需要将结构中的status利用StatusToString转换为字符串。如下
    // std::string status = InsSDK::StatusToString(it->status); it为上述vector的迭代器


## 使用python sdk工作

### 1. 初始化Client
    import ins_sdk  # 假设python的模块文件为ins_sdk.py，且该文件与python所需的动态链接库libins_py.so需在同一目录中
    sdk = ins_sdk.InsSDK(members) # members为描述集群信息的字符串，格式为主机名+端口，多个名称用逗号分隔

### 2. 随机读
    key = 'key_123'
    value = sdk.get(key) # 此时value中存储获取的值，若不存在返回空。具体信息需查询错误码
    err = sdk.error() # err中是描述操作信息的字符串，查询该字符串表示操作信息。该字符串与主页中SDKError相比仅去掉了开头的k。下略

### 3. 区间扫描
    start_key = 'a'
    end_key = 'z'
    result = sdk.scan(start_key, end_key) # result是一个迭代器，详见ins_sdk.py中的class ScanResult
    for key, value in result:
        print key, value

### 4. 分布式锁
    lock_name = '/ps/se/ac'
    sdk.lock(lock_name) # Lock会一直阻塞直到抢到锁
    # sdk通过心跳和iNexus集群保持活跃，一旦超过一定时间不汇报心跳(默认6秒)，则该sdk加的锁自动失效，可以被其他client抢得。
    sdk.trylock(lock_name) # TryLock不会阻塞，如果调用者抢不到锁，就返回false, 用户自己决定重试策略
    sdk.unlock(lock_name) # UnLock用于解除之前的锁定，特别地，只有同一个sdk才可以解除自己的锁，详见主页的介绍

### 5. Watch数据变更
    # watch支持直接watch一个key，也同时watch一些key的"父节点"
    def callback(param, error): # 定义回调函数。该函数两个参数分别是WatchParam和error的字符串
        print 'watch callback:'
        print 'key: ' + param.key
        print 'value: ' + param.value
        print 'deleted:', param.deleted
        print 'context:', param.context
        print 'error: ' + error
    context = 'callback context' # context可以为python支持的任意类型，包括自定义的object类型
    sdk.watch('/ps/se/tera/ts', callback, context)
    # 第二个参数是回调函数，第三个参数是回调函数可以用的用户自定义数据

### 6. 用户操作
    # 用户用于隔离数据，提供namespace服务和做接入权限控制。详见主页
    sdk.register('username', 'password') # 注册一个新用户
    sdk.login('username', 'password') # 以username用户的身份登录
    # 此处进行一些操作，这些操作与其他登录用户以及非登录用户均是隔离的
    sdk.logout() # 登出该用户，返回未登录状态。在登录其他用户前需要先登出

### 7. 集群状态
    cluster_list = sdk.show() # cluster_list得到一个字典列表，每个项都是一个描述节点状态的字典
    # 字典的key的列表可以检查ins_sdk.ClusterInfo
