# 设计文档

## 概述

本设计文档描述了7天热门商品API接口的技术实现方案。该功能将集成到现有的 litemall-admin-api 项目中，遵循项目现有的架构模式和编码规范。

## 架构

### 整体架构
基于现有的Spring Boot + MyBatis架构，采用分层设计：
- **控制器层 (Controller)**: 处理HTTP请求和响应
- **服务层 (Service)**: 业务逻辑处理
- **数据访问层 (DAO/Mapper)**: 数据库操作
- **域模型层 (Domain)**: 数据传输对象

### 技术栈
- Spring Boot 2.x
- MyBatis
- Apache Shiro (权限控制)
- MySQL (数据存储)
- PageHelper (分页支持)

## 组件和接口

### 1. 控制器组件 (AdminHotProductsController)

**位置**: `org.linlinjava.litemall.admin.web.AdminHotProductsController`

**职责**:
- 处理热门商品API请求
- 参数验证和转换
- 权限验证
- 响应格式化

**主要接口**:
```java
@GetMapping("/list")
@RequiresPermissions("admin:hotproducts:list")
public Object getHotProducts(
    @RequestParam(defaultValue = "1") Integer page,
    @RequestParam(defaultValue = "10") Integer limit
)
```

### 2. 服务组件 (AdminHotProductsService)

**位置**: `org.linlinjava.litemall.admin.service.AdminHotProductsService`

**职责**:
- 热门商品业务逻辑处理
- 数据聚合和计算
- 缓存管理（可选）

**主要方法**:
```java
public Object getHotProductsList(Integer page, Integer limit)
public List<HotProductVo> calculateHotProducts()
```

### 3. 数据访问组件

**自定义Mapper**: `org.linlinjava.litemall.db.dao.HotProductsMapper`

**职责**:
- 执行复杂的热门商品统计查询
- 优化数据库查询性能

**主要查询**:
```sql
-- 查询最近7天热门商品
SELECT 
    og.goods_id,
    g.name as goods_name,
    SUM(og.number) as total_sales,
    COUNT(DISTINCT og.order_id) as order_count
FROM litemall_order_goods og
JOIN litemall_order o ON og.order_id = o.id
JOIN litemall_goods g ON og.goods_id = g.id
WHERE o.add_time >= DATE_SUB(NOW(), INTERVAL 7 DAY)
    AND o.deleted = 0 
    AND og.deleted = 0
    AND g.deleted = 0
    AND o.order_status IN (201, 301, 401, 402)  -- 有效订单状态
GROUP BY og.goods_id, g.name
ORDER BY total_sales DESC
```

### 4. 数据传输对象

**HotProductVo**: 热门商品视图对象
```java
public class HotProductVo {
    private Integer goodsId;        // 商品ID
    private String goodsName;       // 商品名称（可选）
    private Integer totalSales;     // 总销量
    private Integer orderCount;     // 订单数量
}
```

## 数据模型

### 涉及的数据表

1. **litemall_order** (订单表)
   - id: 订单ID
   - add_time: 创建时间
   - order_status: 订单状态
   - deleted: 删除标记

2. **litemall_order_goods** (订单商品表)
   - order_id: 订单ID
   - goods_id: 商品ID
   - number: 购买数量
   - deleted: 删除标记

3. **litemall_goods** (商品表)
   - id: 商品ID
   - name: 商品名称
   - deleted: 删除标记

### 数据关系
```mermaid
erDiagram
    litemall_order ||--o{ litemall_order_goods : "一对多"
    litemall_goods ||--o{ litemall_order_goods : "一对多"
    
    litemall_order {
        int id PK
        datetime add_time
        short order_status
        boolean deleted
    }
    
    litemall_order_goods {
        int order_id FK
        int goods_id FK
        short number
        boolean deleted
    }
    
    litemall_goods {
        int id PK
        string name
        boolean deleted
    }
```

## 错误处理

### 错误类型和处理策略

1. **权限错误**
   - 401 未授权: 用户未登录
   - 403 禁止访问: 用户无管理员权限
   - 处理: 由Shiro框架自动处理

2. **参数错误**
   - 400 参数错误: 分页参数无效
   - 处理: 使用Spring Validation进行参数校验

3. **业务错误**
   - 500 服务器错误: 数据库查询异常
   - 处理: 统一异常处理器捕获并返回标准错误响应

4. **数据错误**
   - 空结果: 返回空列表和成功状态
   - 处理: 正常业务逻辑，不视为错误

### 错误响应格式
```json
{
    "errno": 500,
    "errmsg": "系统内部错误",
    "data": null
}
```

## 测试策略

基本的功能验证测试，确保API能够正常工作和返回预期结果。

## 安全考虑

### 权限控制
- 使用Apache Shiro进行权限验证
- 要求用户具有 `admin:hotproducts:list` 权限
- 继承现有的管理员权限体系

### 数据安全
- 只返回商品ID，不暴露敏感商品信息
- 使用参数化查询防止SQL注入
- 限制分页大小防止大量数据泄露

### 访问控制
- 记录API访问日志用于审计
- 实施请求频率限制（可选）
- 验证请求来源和用户身份

