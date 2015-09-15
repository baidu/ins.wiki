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
    bool ret = sdk->Get(key, &value, &err);
    // ret == true表示成功读取
    // ret == false表示读取失败或者改key不存在
    // err返回错误码，详见主页

### 3. 随机写
    galaxy::ins::sdk::SDKError err;
    std::string key = "key_123";
    std::string value = "value_123";
    bool ret = sdk->Put(key, value, &err);
    // ret == true表示成功写入
    // ret == false表示写入失败或集群无法提供服务
    // err返回错误码，详见主页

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


