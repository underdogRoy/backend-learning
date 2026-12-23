在设计数据库的时候我应该想到哪些内容，如何和业务一一对应，再给我一些业务场景让我自己思考答案
我们先把自己代入一个刚入职的 Junior Backend Engineer。

假设产品经理（PM）给了你一个业务需求，让你负责后端开发。你打开 IntelliJ，准备创建 Spring Boot 项目。

但是，在写第一行代码之前，你需要完成一项非常重要的工作——将现实世界中的业务需求转化为数据库能够存储和管理的数据。

这个过程叫作 Data Modeling（数据建模）。

我会先带你完整做一遍，然后给你几个难度递增的真实业务场景，让你自己设计数据库。

一、拿到业务需求后，应该考虑什么？
以后无论遇到什么业务，你都可以按照下面这七个步骤分析。

步骤	需要思考的问题	对应的数据库知识
①	业务中有哪些对象？	Entity（实体）
②	每个对象需要保存什么信息？	Column（字段）
③	如何唯一识别一个对象？	Primary Key（主键）
④	不同对象之间有什么关系？	Foreign Key（外键）
⑤	对象在业务中会发生什么变化？	Status（状态）
⑥	有哪些事情绝对不能发生？	Constraint（约束）
⑦	用户会如何查询和修改数据？	Index、Transaction（索引、事务）
我们现在用之前的预约系统，一步一步走下来。

二、从业务需求推导数据库设计
Step 1：阅读产品经理给你的需求
假设产品经理给你下面这段话。

客户在 Best Buy 购买家电之后，可以预约上门安装服务。客户能够查看未来七天的可用时间段，每个时间段最多可以接受五个预约。客户可以创建预约、取消预约、修改预约，也可以查看自己的历史预约记录。

作为新人，你应该养成一个习惯，先找名词，再找动词，最后找限制条件。

找名词（Nouns）
名词通常是潜在的数据库实体。

业务中的名词	英文	是否考虑独立建表
客户	Customer	是
家电商品	Product	是
订单	Order	是
预约	Appointment	是
时间段	Time Slot	是
安装服务	Service	根据业务复杂度决定
历史预约记录	Appointment History	根据历史记录需求决定
五个名额	Capacity	作为时间段的字段
你可能会问，为什么有些需要建表，有些只需要一个字段？

一个简单的判断方法是考虑以下几个问题。

它有没有独立存在的意义？
它有没有自己的属性？
它有没有自己的生命周期？
它是否会被多个其他对象引用？
例如客户有姓名、电话、地址，也有注册、修改信息、注销等行为，因此适合独立建表。

而最大预约数量 capacity 只是描述某个时间段的属性，所以暂时只需要一个字段。

找动词（Verbs）
动词通常对应 API 和数据库操作。

业务动作	API	数据库操作
查看可用时间段	GET	SELECT
创建预约	POST	INSERT、UPDATE
取消预约	DELETE 或 PATCH	UPDATE
修改预约	PATCH	UPDATE
查看历史预约	GET	SELECT
这里有一个值得注意的地方。

为什么取消预约使用 UPDATE，而不是 DELETE？

因为产品经理还要求客户能够查看历史预约记录。

如果我们直接删除数据库中的记录，就无法知道这个客户曾经创建过这条预约。

因此，我们可以通过修改状态来实现取消预约。

UPDATE appointments
SET status = 'CANCELLED'
WHERE id = 1001;

这就是业务需求影响数据库设计的一个例子。

找限制条件（Business Rules）
业务描述	需要考虑的规则
未来七天	时间范围限制
最多五个预约	容量限制
购买家电之后才能预约	订单有效性验证
查看自己的预约	数据访问权限
可以取消预约	状态转换规则
可以修改预约	新旧时间段的容量变化
这些限制条件往往是后端开发中最容易出现 Bug 的地方。

三、哪些问题需要提前和产品经理确认？
这是新人非常容易忽略的一步。

产品经理给你的需求通常是不完整的。作为后端工程师，你需要主动发现业务中的模糊之处。

例如刚才的预约系统。

你需要询问的问题	为什么需要知道
一个客户可以创建多个预约吗？	决定客户和预约的关系
一个订单可以对应多个预约吗？	决定订单和预约的关系
一个预约可以安装多个商品吗？	决定是否需要关联表
不同地区的预约容量相同吗？	决定是否需要地区信息
取消预约之后可以重新预约吗？	决定唯一性约束
是否需要保存每一次修改记录？	决定是否需要历史表
预约开始前多久可以取消？	决定业务校验逻辑
一个安装人员可以同时负责几个预约？	决定人员调度设计
修改预约失败后，原预约是否保留？	决定事务设计
你会发现，产品经理的一个回答，就可能改变整个数据库的结构。

例如，产品经理告诉你，一个订单只能创建一个预约，你可能会考虑让 order_id 具有唯一性。

但是如果产品经理告诉你，一笔订单中可能同时购买冰箱和电视，并且需要分别预约安装，那么你就需要重新考虑这个设计。

四、如何决定每张表有哪些字段？
这里有一个非常实用的方法。

先用一句话描述这张表中的一行数据代表什么。

如果你无法清晰描述一行数据的含义，说明你可能还没有完全理解这张表的职责。

为了简化教学，我们暂时假设：

一个客户可以拥有多个订单。
一个订单可以产生多个预约记录。
一个预约只对应一个时间段。
一个预约占用一个名额。
一个时间段可以接受多个预约。
1. Customers 客户表
一行数据代表一个客户。

字段	数据类型	业务原因
id	BIGINT	唯一识别客户
name	VARCHAR	知道客户叫什么
email	VARCHAR	发送预约确认邮件
phone	VARCHAR	安装人员联系客户
created_at	TIMESTAMP	知道客户何时注册
updated_at	TIMESTAMP	知道信息何时被修改
示例数据：

id	name	email	phone
1	Roy	roy@example.com	4081111111
2	Bob	bob@example.com	4082222222
2. Orders 订单表
一行数据代表一次购买产生的订单。

字段	数据类型	业务原因
id	BIGINT	唯一识别订单
customer_id	BIGINT	知道是谁购买的
total_amount	DECIMAL	订单金额
status	VARCHAR	判断订单是否有效
created_at	TIMESTAMP	订单创建时间
示例数据：

id	customer_id	total_amount	status
501	1	1299.99	PAID
502	1	599.99	PAID
503	2	899.99	CANCELLED
这里第一次出现了 Foreign Key（外键）。

customer_id 指向 Customers 表中的 id。

为什么不直接把客户的姓名、电话、邮箱全部再写一遍？

因为一个客户可能有100个订单。重复保存这些信息会增加维护成本，还可能出现数据不一致。

当然，如果业务需要保存下单当时的收货地址，就应该单独保留当时的地址快照。这个问题在后面的练习中会遇到。

3. Appointment Slots 时间段表
一行数据代表一个可以提供安装服务的时间段。

字段	数据类型	业务原因
id	BIGINT	唯一识别时间段
start_time	TIMESTAMP	安装开始时间
end_time	TIMESTAMP	安装结束时间
capacity	INT	最大预约数量
booked	INT	当前已预约数量
status	VARCHAR	时间段是否开放
示例数据：

id	日期	时间	capacity	booked	status
101	12/25	09:00–10:00	5	3	OPEN
102	12/25	10:00–11:00	5	5	OPEN
103	12/25	11:00–12:00	5	0	CLOSED
这里又有一个问题。

为什么已经有了 booked 和 capacity，还需要 status？

因为可能出现某个时间段还有名额，但是由于安装人员临时请假，公司决定暂停接受新预约。

因此，判断一个时间段是否可用，需要同时满足：

WHERE booked < capacity
AND status = 'OPEN'

这就是从现实业务中发现潜在需求。

4. Appointments 预约表
一行数据代表客户创建的一次预约。

字段	数据类型	业务原因
id	BIGINT	唯一识别预约
order_id	BIGINT	对应哪个订单
slot_id	BIGINT	预约了哪个时间段
status	VARCHAR	当前预约状态
created_at	TIMESTAMP	什么时候预约的
updated_at	TIMESTAMP	什么时候修改的
cancelled_at	TIMESTAMP	什么时候取消的
cancel_reason	VARCHAR	为什么取消
示例数据：

id	order_id	slot_id	status
1001	501	101	CONFIRMED
1002	502	102	CONFIRMED
1003	501	103	CANCELLED
这里留意一个细节。

为什么我这次没有在 Appointments 表中添加 customer_id？

因为我们已经可以通过 order_id 找到订单，再通过订单找到客户。

appointment.order_id → order.customer_id
如果后续发现查询客户的预约非常频繁，并且关联查询成为性能瓶颈，也可以考虑冗余保存 customer_id，同时处理好数据一致性。

五、如何设计表与表之间的关系？
数据库设计中最常见的三种关系，必须理解。

1. One-to-One（一对一）
例如，一个用户对应一份个人资料。

USER
bigint
id
PK
string
email
USER_PROFILE
bigint
id
PK
bigint
user_id
FK,UK
string
address
string
avatar
has
user_id 同时具有唯一性约束，保证一个用户最多对应一份资料。

2. One-to-Many（一对多）
例如，一个客户可以拥有多个订单。

CUSTOMER
bigint
id
PK
string
name
ORDERS
bigint
id
PK
bigint
customer_id
FK
decimal
amount
places
记住一个非常实用的规律。

一对多的关系，外键通常放在多的那一边。

因为每个订单只需要保存一个 customer_id。

3. Many-to-Many（多对多）
例如，一个学生可以选择多门课程，一门课程也可以被多个学生选择。

这种情况下通常需要一张中间表。

STUDENT
bigint
id
PK
string
name
ENROLLMENT
bigint
student_id
FK
bigint
course_id
FK
datetime
enrolled_at
string
grade
COURSE
bigint
id
PK
string
name
has
has
中间表甚至可以记录这段关系本身的信息，例如选课时间、考试成绩。

4. 回到我们的预约系统
目前的数据库关系如下。

CUSTOMERS
bigint
id
PK
string
name
string
email
string
phone
ORDERS
bigint
id
PK
bigint
customer_id
FK
decimal
total_amount
string
status
APPOINTMENTS
bigint
id
PK
bigint
order_id
FK
bigint
slot_id
FK
string
status
datetime
created_at
datetime
cancelled_at
APPOINTMENT_SLOTS
bigint
id
PK
datetime
start_time
datetime
end_time
int
capacity
int
booked
string
status
places
generates
accepts
这张图就叫作 ER Diagram（实体关系图）。

在真实工作中，后端工程师经常会先画出这样的图，再和团队讨论数据库设计。

六、如何验证数据库设计是否合理？
这是非常重要的一步。

设计完数据库之后，你需要把产品经理给你的每一条业务需求重新走一遍，看看现有的数据库能不能支持。

场景一：Roy 查询未来七天的可用预约
需要访问哪张表？

appointment_slots

SELECT *
FROM appointment_slots
WHERE start_time >= NOW()
AND start_time < NOW() + INTERVAL '7 days'
AND booked < capacity
AND status = 'OPEN';

现有字段能够支持这个需求。

场景二：Roy 查询自己的所有预约
需要访问 Orders 和 Appointments 两张表。

SELECT a.*
FROM appointments a
JOIN orders o
ON a.order_id = o.id
WHERE o.customer_id = 1;

现有的表关系也能够支持这个需求。

场景三：Roy 创建一个预约
需要执行哪些操作？

检查订单是否存在。
检查订单是否属于 Roy。
检查订单是否满足预约条件。
检查时间段是否开放并且有剩余名额。
占用一个名额。
创建预约记录。
其中最后两个写操作需要放在同一个数据库事务中，并且需要防止并发超卖。

例如占用名额时可以使用带条件的更新。

UPDATE appointment_slots
SET booked = booked + 1
WHERE id = 101
AND booked < capacity
AND status = 'OPEN';

如果影响行数为 1，说明成功占用了名额。

如果影响行数为 0，说明当前时间段不满足预约条件。

场景四：Roy 取消预约
需要修改两张表。

表	修改内容
appointments	status 改成 CANCELLED
appointment_slots	booked 减少 1
但是现在又出现了一个问题。

如果 Roy 连续点击两次取消按钮怎么办？

假设原来有三个预约。

操作	booked
初始状态	3
第一次取消	2
第二次取消	1 ❌
明明只取消了一个预约，系统却释放了两个名额。

因此，我们需要确保只有第一次成功从 CONFIRMED 转换到 CANCELLED 时，才释放对应的名额。

这就是为什么后端工程师需要考虑 Idempotency（幂等性）。

场景五：Roy 修改预约
Roy 原来预约了上午9点，现在希望修改到下午2点。

数据库需要完成三个操作。

新时间段占用一个名额。
修改预约记录中的 slot_id。
原时间段释放一个名额。
如果执行到一半，新时间段已经被其他人抢走了怎么办？

如果原时间段释放成功，但是新时间段预约失败怎么办？

这就引出了事务、并发控制和失败回滚的问题。

场景六：产品经理提出新需求
我希望能够知道每个客户修改了多少次预约，以及每一次是从什么时间修改到什么时间的。

现在我们重新检查 Appointments 表。

id	order_id	slot_id	status
1001	501	104	CONFIRMED
你能知道 Roy 最开始预约的是哪个时间段吗？

不能。

因为每次执行 UPDATE，原来的 slot_id 就被覆盖了。

于是，我们需要考虑增加一张表。

Appointment History

id	appointment_id	old_slot_id	new_slot_id	action	changed_at
1	1001	NULL	101	CREATED	12/21
2	1001	101	103	RESCHEDULED	12/22
3	1001	103	104	RESCHEDULED	12/23
现在数据库就可以回答这些问题了。

你也看到了，真实企业中的数据库设计经常随着业务需求不断演变。

七、数据库设计中，新人容易忽略的五个问题
1. 哪些数据需要保存，哪些数据可以计算？
例如我们的预约系统。

capacity = 5
booked = 3
available = 2
是否需要同时保存这三个字段？

如果数据变成下面这样呢？

capacity = 5
booked = 3
available = 4
出现了矛盾。

因此，能够通过简单计算得到的字段，通常可以先不保存。

甚至 booked 本身也可以通过查询有效预约记录获得。

SELECT COUNT(*)
FROM appointments
WHERE slot_id = 101
AND status = 'CONFIRMED';

那么为什么我们之前还保存了 booked？

方案	优点	缺点
每次 COUNT	减少冗余数据	查询可能变慢
保存 booked	查询和容量扣减方便	需要维护数据一致性
两种方案都需要考虑并发预约时的正确性。

这就是数据库设计中的性能与一致性权衡。

2. 当前数据和历史数据是否都需要？
例如：

商品现在的价格和购买时的价格。
客户现在的地址和下单时的地址。
员工现在的工资和过去的工资。
预约现在的时间和之前的时间。
这些数据在业务上具有不同的含义。

如果历史信息很重要，就需要在设计数据库时提前考虑。

3. 数据是否存在不同的状态？
以预约为例。

PENDING
CONFIRMED
EXPIRED
CANCELLED
IN_PROGRESS
COMPLETED
你需要考虑哪些状态之间允许转换。

当前状态	操作	是否允许
PENDING	确认预约	✅
CONFIRMED	取消预约	✅
COMPLETED	取消预约	❌
CANCELLED	开始安装	❌
这就是 State Machine（状态机）的基本思想。

4. 哪些错误必须由数据库阻止？
例如时间段容量。

capacity INT NOT NULL CHECK (capacity > 0),

booked INT NOT NULL DEFAULT 0,

CHECK (booked >= 0 AND booked <= capacity)

即使以后某个开发人员写错了 Java 代码，数据库也可以拒绝违反这些约束的数据。

常用的约束包括：

约束	作用
PRIMARY KEY	唯一识别记录
FOREIGN KEY	保证关联记录有效
NOT NULL	防止必要字段为空
UNIQUE	防止指定数据重复
CHECK	限制数值或数据范围
DEFAULT	提供默认值
5. 未来最频繁的查询是什么？
设计索引之前，需要先知道业务如何访问数据。

高频业务操作	可以考虑的索引
根据邮箱查找客户	(email)
查询客户的订单	(customer_id)
查询订单对应的预约	(order_id)
查询某个时间段的有效预约	(slot_id, status)
查询某个预约的修改历史	(appointment_id, changed_at)
实际是否需要这些索引，还要结合数据量、查询计划和写入频率来判断。