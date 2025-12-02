# Ansible部署优化方案

本项目使用Ansible角色模块优化部署流程，提供可重用、模块化的基础设施即代码(IaC)方案。

## 项目结构

```
ansible-deployment/
├── ansible.cfg                 # Ansible配置文件
├── inventory/
│   └── hosts.ini              # 主机清单
├── group_vars/
│   ├── all.yml                # 全局变量
│   ├── webservers.yml         # Web服务器组变量
│   └── dbservers.yml          # 数据库服务器组变量
├── roles/
│   ├── common/                # 通用角色
│   │   ├── tasks/
│   │   ├── handlers/
│   │   ├── vars/
│   │   └── templates/
│   ├── web/                   # Web服务器角色
│   │   ├── tasks/
│   │   ├── handlers/
│   │   ├── vars/
│   │   └── templates/
│   └── database/              # 数据库角色
│       ├── tasks/
│       ├── handlers/
│       ├── vars/
│       └── templates/
└── playbooks/
    ├── site.yml               # 主部署playbook
    ├── deploy.yml             # 应用部署
    ├── backup.yml             # 备份脚本
    └── health_check.yml       # 健康检查
```

## 角色说明

### 1. Common（通用角色）
- 系统更新和基础工具安装
- 用户和组创建
- 目录结构初始化
- 系统参数优化（sysctl）
- SSH安全配置
- Firewall配置
- 监控工具部署

### 2. Web（Web服务器角色）
- Nginx安装和配置
- PHP-FPM安装
- 虚拟主机配置
- 反向代理和缓存设置
- 日志轮转配置
- 性能优化

### 3. Database（数据库角色）
- MySQL安装和配置
- 用户权限管理
- 主从复制配置
- 备份目录创建
- 数据库初始化
- 二进制日志配置

## 使用指南

### 前置条件
```bash
# 安装Ansible
pip install ansible>=2.10

# 安装必要的Galaxy集合
ansible-galaxy install community.mysql
```

### 配置清单

编辑 `inventory/hosts.ini`，添加你的服务器信息：

```ini
[webservers]
web1 ansible_host=192.168.1.10 ansible_user=ubuntu
web2 ansible_host=192.168.1.11 ansible_user=ubuntu

[dbservers]
db1 ansible_host=192.168.1.20 ansible_user=ubuntu
```

### 配置变量

编辑 `group_vars/` 下的YAML文件配置变量。

### 运行部署

#### 完整部署
```bash
ansible-playbook playbooks/site.yml
```

#### 仅部署Web服务器
```bash
ansible-playbook playbooks/site.yml --tags web
```

#### 仅部署数据库
```bash
ansible-playbook playbooks/site.yml --tags database
```

#### 通用配置
```bash
ansible-playbook playbooks/site.yml --tags common
```

#### 应用部署
```bash
ansible-playbook playbooks/deploy.yml
```

#### 数据备份
```bash
ansible-playbook playbooks/backup.yml
```

#### 健康检查
```bash
ansible-playbook playbooks/health_check.yml
```

### 标签系统

使用标签进行精细控制：

```bash
# 仅安装包
ansible-playbook playbooks/site.yml --tags packages

# 仅配置Nginx
ansible-playbook playbooks/site.yml --tags nginx

# 跳过某些任务
ansible-playbook playbooks/site.yml --skip-tags security
```

## 优化特点

### 1. 模块化设计
- 角色独立，可重用
- 清晰的职责划分
- 易于维护和扩展

### 2. 性能优化
- 并行执行（forks=20）
- 缓存事实
- 跳过未改变的主机

### 3. 安全性
- SSH硬化
- 防火墙配置
- 安全头配置
- 无密码认证

### 4. 可观测性
- 完整的日志记录
- 任务标签化
- 健康检查
- 变更跟踪

### 5. 高可用性
- 数据库主从复制
- 负载均衡配置
- 服务监控和自启动
- 自动故障转移支持

## Vault集成

敏感信息使用Ansible Vault加密：

```bash
# 创建vault密钥文件
ansible-vault create vault.yml

# 编辑vault文件
ansible-vault edit vault.yml

# 运行时使用vault
ansible-playbook playbooks/site.yml --vault-password-file=vault.pwd
```

Vault文件内容示例：
```yaml
vault_mysql_root_password: "your-secure-password"
vault_db_password: "your-db-password"
vault_repl_password: "your-replication-password"
```

## 最佳实践

1. **清单管理**
   - 按环境组织清单
   - 使用组变量
   - 避免硬编码IP

2. **变量层级**
   - group_vars用于组级配置
   - host_vars用于主机特定配置
   - roles中的defaults作为后备

3. **错误处理**
   - 使用register捕获结果
   - 适当使用ignore_errors
   - 验证关键操作

4. **版本控制**
   - 配置文件版本化
   - 模板变更跟踪
   - 定期备份

5. **测试**
   - 在测试环境验证
   - 使用--check模式进行预检
   - 实施健康检查

## 常见问题

### Q: 如何添加新的角色？
A: 在roles目录下创建新目录，按照标准角色结构创建tasks、handlers、vars等。

### Q: 如何修改默认配置？
A: 编辑group_vars或host_vars中的YAML文件。

### Q: 如何处理敏感数据？
A: 使用Ansible Vault加密敏感变量。

### Q: 如何实施蓝绿部署？
A: 创建两个主机组，轮流更新。

## 故障排除

```bash
# 调试模式
ansible-playbook playbooks/site.yml -vvv

# 检查语法
ansible-playbook playbooks/site.yml --syntax-check

# 列表模式查看任务
ansible-playbook playbooks/site.yml --list-tasks

# 特定主机执行
ansible-playbook playbooks/site.yml -i inventory/hosts.ini -l web1
```

## 扩展建议

1. 添加Docker/Kubernetes支持
2. 集成监控系统（Prometheus/Grafana）
3. 实施日志聚合（ELK Stack）
4. 配置CI/CD管道
5. 实现自动扩展策略

## 许可证

MIT License

## 支持

有任何问题或建议，请提交Issue或Pull Request。
