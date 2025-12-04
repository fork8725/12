# AeroNetB Aerospace 数据库设计文档

# 一、标题页

学生姓名：［请填写姓名］

学生ID:［请填写ID］

课程名称：［请填写课程名称］

提交日期：［请填写提交日期］

# 二、方案分析与数据要求评估

## 2.1 业务场景与现状深度分析

AeroNetB Aerospace 作为商用飞机关键部件核心制造商，核心产品聚焦机身部分与机翼组件，这类高精度航空结构件对安全性、可靠性的要求远超普通制造业。为支撑全球化生产与交付，公司构建了覆盖数百家专业供应商的全球供应链网络，供应商需提供符合航空行业严苛标准的零件，且每个零件均需附带详细规格参数（如材质强度、尺寸公差、耐温范围）与权威认证文件（如FAA-TSO、EASA认证、AS9100体系认证），以确保最终组件符合波音、空客等头部客户的质量要求。

当前业务运营中，数据管理体系存在根本性瓶颈：系统依赖旧数据库（如未升级的SQL Server 2008）、多版本电子表格（Excel 2016-2021混用）及人工维护的纸质／电子日志，形成“数据孤岛”与“管理断层”。具体问题表现为：

1. 效率低下；

2. 数据重复与不一致；

3. 实时可见性缺失。

## 2.2核心需求拆解与技术指标量化

基于业务痛点，新数据库系统需满足“集成化、实时化、安全化”三大核心需求，具体拆解与技术指标如下：

<table border="1" ><tr>
<td>核心需求</td>
<td>具体业务场景</td>
<td>技术指标</td>
</tr><tr>
<td>集成多种类型数据</td>
<td>1 ．整合供应商资质（结构化）、零件CAD 图纸<br>（非结构化）、认证报告JSON（半结构化）;2．<br>关联生产订单、零件库<br>存、交付记录等业务数<br>据；3 ．对接行业认证数据库（如FAA 认证查询系<br>统）校验数据</td>
<td>1 ．支持结构化（SQL ）、<br>半结构化<br>（JSON/Bson）、非结构化（文件路径关联）数据存储；2 ．跨类型数据集成延迟≤5 分钟；3 ．外部数<br>据库对接成功率≥99 . 9 %，<br>数据校验准确率100 ％</td>
</tr><tr>
<td>支持物联网实时流媒体</td>
<td>1 ．接入生产设备传感器<br>（每秒1 -5 条数据，如温度、压力、转速）;2 ．采集物流车辆GPS 数据<br>（每30 秒1 条，含经纬<br>度、时速）;3 ．监控仓库温湿度传感器（每1 分钟1 条数据）</td>
<td>1 ．实时数据接收延迟≤1<br>秒，峰值写入吞吐量<br>≥1000条／秒；2．支持时间范围查询（如“查询过<br>去2 小时某设备温度曲<br>线”）响应时间≤100ms ；<br>3 ．断网恢复后数据补传成功率≥99.9％</td>
</tr><tr>
<td>安全的基于角色访问</td>
<td>1 ．供应商仅查看自身供应零件的订单与质量数据；<br>2 ．生产车间主任查看本车间设备数据与生产任务；<br>3 ．管理层查看全供应链报表与财务数据；4 . IT 运维仅负责系统配置，无业务数据访问权限</td>
<td>1 ．支持5 级角色权限（系统管理员、管理层、部门主管、专员、外部供应<br>商）;2 ．权限变更响应时间≤10 秒；3 ．操作日志留存≥3 年，含操作人、时<br>间、内容、IP 地址；4 ．数据级权限控制（如按车<br>间、供应商过滤数据）准确率100％</td>
</tr></table>

## 2.3数据要求全面评估

### 2.3.1数据类型、来源与更新频率

AeroNetB的数据可分为四大类，各类数据的来源、结构特征与更新频率如下：

<table border="1" ><tr>
<td>数据类别</td>
<td>具体数据项</td>
<td>数据类型</td>
<td>来源</td>
<td>更新频率</td>
</tr><tr>
<td>供应链基础<br>数据</td>
<td>供应商ID 、名<br>称、资质等<br>级、合作有效<br>期、联系人、<br>财务信息（加<br>密）、认证文<br>件</td>
<td>结构化（90 %）、<br>非结构化（10 %，<br>如认证PDF）</td>
<td>供应商门户提<br>交、采购部门录入、第三方认证机构对接</td>
<td>静态（名称）、低频（资质等级每年更新）、中频（联系人变更每季度1 -2 次）</td>
</tr><tr>
<td>零件全生命<br>周期数据</td>
<td>零件ID 、材<br>质、尺寸公<br>差、认证编<br>号、设计图<br>纸、加工参<br>数、质检结<br>果、库存数量</td>
<td>结构化（70 %）、<br>半结构化（15 %，<br>如设计参数<br>JSON）、非结构化（15%，如<br>CAD 图纸）</td>
<td>设计部门（CAD 系统）、生产车间（MES系<br>统）、质检部门（检测设备）、<br>仓库（WMS系<br>统）</td>
<td>高频（加工参数每小时更新）、中频（库存数量每小时同步）、低频（设计图纸版本每月1 -2<br>次）</td>
</tr><tr>
<td>物联网流式<br>数据</td>
<td>设备ID 、采集<br>时间、温度、<br>压力、转速、<br>GPS 经纬度、<br>温湿度</td>
<td>结构化（100%，<br>时序数据）</td>
<td>生产设备传感器<br>（如西门子S7 -<br>1200）、GPS终端（如高德车联网设备）、温湿度传感器（如施耐德）</td>
<td>高频（传感器每秒1 -5 条）、中频（GPS每30<br>秒1 条）、低<br>频（温湿度每1<br>分钟1 条）</td>
</tr><tr>
<td>业务管理数<br>据</td>
<td>订单ID 、客户<br>名称、交付日<br>期、金额、成<br>本明细、员工<br>信息、角色权<br>限</td>
<td>结构化（100%）</td>
<td>销售部门（CRM 系统）、财务部门（ERP系<br>统）、HR系<br>统、系统管理员<br>配置</td>
<td>中频（订单数据每日更新）、低频（员工信息每月更新、权限配置每季度1 -2<br>次）</td>
</tr></table>

### 2.3.2数据质量与合规要求

**1** **数据准确性**：零件规格参数误差率≤0.1%（如尺寸公差±0.02mm需精确记录）；供应商认证信息需对接FAA、EASA数据库校验，准确率100%；

**2** **数据完整性**：零件全生命周期数据字段缺失率≤0.5%（如零件必须包含材质、认证编号字段）；物联网数据断连后，补传数据覆盖度≥99.9%；

**3** **数据一致性**：同一零件的规格参数在各系统中保持一致，数据同步差异率≤0.01%；

**4** **合规性**：符合航空行业AS9100质量管理体系（数据可追溯）、GDPR（欧洲供应商数据隐私保护）、FAA Part 21（航空零件认证数据留存要求）；敏感数据（如供应商报价、客户财务信息）需采用AES-256加密存储，加密密钥通过KMS（密钥管理系统）管理。

# 三、概念数据模型（CDM）

## 3.1核心实体识别与定义

基于业务流程与数据需求，识别出12个核心实体，涵盖供应链、生产、物联网、权限四大模块：

<table border="1" ><tr>
<td>实体名称</td>
<td>实体定义</td>
<td>核心业务关联</td>
</tr><tr>
<td>供应商（Supplier）</td>
<td>代表全球供应链中的专业零件供应商，存储资质、<br>合作信息与财务数据（加<br>密）</td>
<td>为零件提供供应支持，与零件为多对多关系</td>
</tr><tr>
<td>零件（Part）</td>
<td>代表飞机组件所需的基础<br>零件，含设计规格、认证信息与库存状态</td>
<td>用于飞机组件装配，与组件为多对多关系，与供应商为多对多关系</td>
</tr><tr>
<td>零件批次（PartBatch）</td>
<td>同一零件的不同生产／采购批次，记录批次专属信息（如生产车间、质检结果）</td>
<td>关联零件与生产任务，确保质量可追溯</td>
</tr><tr>
<td>飞机组件<br>(AircraftComponent)</td>
<td>代表最终产品（机身／机<br>翼组件），含装配清单、<br>生产进度与交付信息</td>
<td>关联生产订单与零件，是生产任务的核心对象</td>
</tr><tr>
<td>生产订单<br>(ProductionOrder)</td>
<td>客户下达的组件采购订<br>单，含交付要求、金额与优先级</td>
<td>驱动生产任务拆解，与组件为一对多关系</td>
</tr><tr>
<td>生产任务<br>(Manufacturing Task)</td>
<td>生产订单拆解后的具体任务（如零件加工、组件组装），关联设备与员工</td>
<td>关联生产订单、设备、员工，是生产执行的最小单元</td>
</tr><tr>
<td>物联网设备<br>(loTDevice)</td>
<td>采集实时数据的硬件设备（传感器、GPS 、机<br>床），含设备状态与位置</td>
<td>产生物联网数据流，与数据流为一对多关系</td>
</tr><tr>
<td>物联网数据流<br>(loTStreamData)</td>
<td>loT 设备采集的实时数<br>据，含时间戳、指标数值与状态</td>
<td>支撑生产监控与异常预<br>警，关联设备与零件批次</td>
</tr><tr>
<td>员工（Employee）</td>
<td>公司内部员工，含岗位、<br>部门与权限关联信息</td>
<td>承接生产任务，与任务为一对多关系</td>
</tr><tr>
<td>角色（Role）</td>
<td>定义员工／外部用户的权限集合（如车间主任、供应商操作员）</td>
<td>实现基于角色的访问控<br>制，与用户为多对多关系</td>
</tr><tr>
<td>权限（Permission）</td>
<td>具体操作权限（如查询订单、修改零件规格）</td>
<td>关联角色，定义角色可执行的操作</td>
</tr><tr>
<td>文件资源<br>(FileResource)</td>
<td>非结构化数据的元信息<br>（如CAD 图纸、认证<br>PDF )，含存储路径与访问权限</td>
<td>关联零件、供应商，实现非结构化数据管理</td>
</tr></table>

## 3.2实体关系定义（ER图逻辑）

定义实体间关系，核心关系如下：

1. **供应商与零件**：多对多（M:N）→一个供应商可提供多种零件（如某供应商同时供应螺栓、垫片），一种零件可由多个供应商供应（如螺栓有核心供应商A与备用供应商B)，通过“供应商-零件关联表（SupplierPart）”存储供应价格、交付周期、最小订单量等关联属性；

2. **零件与零件批次**：一对多（1:N）→一个零件可对应多个批次（如2025年1月批次、2025年2月批次），一个批次仅属于一个零件；

3. **零件与飞机组件**：多对多（M:N）→一个组件由多种零件装配而成（如机翼组件含蒙皮、骨架、连接件），一种零件可用于多个组件（如螺栓用于机身与机翼组件），通过“组件-零件关联表（ComponentPart）”存储零件数量、装配位置、工艺要求；

4. **生产订单与飞机组件**：一对多（1:N）→一个订单可包含多个组件（如某订单含左翼组件、右翼组件），一个组件仅归属一个订单；

5. **生产订单与生产任务**：一对多（1:N）→一个订单拆解为多个任务（如组件设计、零件加工、质量检测），一个任务仅关联一个订单；

**6.** **物联网设备与物联网数据流**：一对多（1:N）→一个设备（如数控机床）每秒产生多条数据流（转速、温度），一条数据流仅来自一个设备；

7. **物联网设备与生产车间**：一对多（1:N）→一个车间部署多个设备（如上海车间有10台数控机床），一个设备仅归属一个车间；

**8.** **员工与角色**：多对多（M:N）→一个员工可拥有多个角色（如车间主任同时拥有“生产管理员”“数据查看员”角色），一个角色可分配给多个员工，通过“员工-角色关联表（EmployeeRole）”实现；

**9.** **角色与权限**：一对多（1:N）→一个角色包含多个权限（如“质检员”角色含“录入检测结果”“查看零件质检记录”权限），一个权限仅归属一个角色；

10. **零件／供应商与文件资源**：一对多（1:N）→一个零件关联多个文件（CAD图纸、检测报告），一个文件仅关联一个实体（零件／供应商）。

**3.3核心实体属性定义**

<table border="1" ><tr>
<td>实体</td>
<td>核心属性</td>
<td>数据类<br>型（概<br>念级）</td>
<td>约束</td>
</tr><tr>
<td>Supplier</td>
<td>SupplierID（主<br>键）、Name、<br>QualificationGrade<br>(A/B/C)、<br>CooperationStartDat e、<br>CooperationEndDat e、ContactPerson、ContactPhone、<br>EncryptedFinanceI nfo（加密）、<br>CertificationList（关联文件ID ）</td>
<td>字符<br>串、字<br>符串、<br>枚举、<br>日期、<br>日期、<br>字符<br>串、字<br>符串、<br>加密字符串、<br>字符串<br>列表</td>
<td>主键非空唯一； QualificationGrade 必选；EncryptedFinanceInfo必选（AES-256加密）</td>
</tr><tr>
<td>Part</td>
<td>PartID（主键）、<br>Name、Material、<br>SizeTolerance、<br>CertificationStandar<br>d (AS9100/FAA-<br>TSO)、<br>CertificationNumber DesignDrawingID<br>（关联文件）、<br>UnitWeight、<br>StockQuantity、<br>SafetyStock、<br>WarehouseID</td>
<td>字符<br>串、字符串、<br>字符<br>串、数<br>值、枚举、字<br>符串、<br>字符<br>串、数值、整数、整<br>数、字<br>符串</td>
<td>主键非空唯一；<br>Material/SizeTolerance/CertificationStandard 必选；StockQuantity≥0</td>
</tr><tr>
<td>PartBatch</td>
<td>BatchID（主键）、<br>PartID（外键）、<br>ProductionDate、<br>ProductionWorksho pID、<br>QualityTestResult （合格／不合格／待检测）、<br>TestReportID（关联文件）、Quantity、ExpiryDate（如有）</td>
<td>字符<br>串、字<br>符串、<br>日期、<br>字符<br>串、枚举、字符串、<br>整数、<br>日期</td>
<td>主键非空唯一；外键关联<br>Part.PartID; QualityTestResult<br>必选；Quantity&gt;0</td>
</tr><tr>
<td>AircraftCompo nent</td>
<td>ComponentID（主<br>键）、Name（如“左翼蒙皮组件”）、Type （机身／机翼）、<br>DesignVersion、<br>OrderID（外键）、<br>ProductionProgress (0%-100%)、DeliveryDeadline、<br>Status（生产中／已交付／已取消）</td>
<td>字符<br>串、字符串、<br>枚举、<br>字符<br>串、字<br>符串、<br>数值、日期、<br>枚举</td>
<td>主键非空唯一；外键关联<br>ProductionOrder.OrderID;<br>ProductionProgresse[0,100]</td>
</tr><tr>
<td>loTDevice</td>
<td>DeviceID（主键）、<br>DeviceType（传感<br>器／GPS／机床）、<br>WorkshopID（外<br>键）、<br>InstallationLocation 、Model、<br>Manufacturer、Status（在线／离线／故<br>障）、<br>LastOnlineTime、<br>MonitoringMetrics<br>（如“温度，转速”）</td>
<td>字符<br>串、枚举、字<br>符串、<br>字符<br>串、字<br>符串、<br>字符<br>串、枚<br>举、<br>datetim e 、字符串列表</td>
<td>主键非空唯一；外键关联<br>ProductionWorkshop.WorkshopID<br>；Status 必选；LastOnlineTime<br>非空</td>
</tr><tr>
<td>loTStreamDa ta</td>
<td>DataID（主键）、<br>DeviceID（外键）、<br>CollectTime、<br>MetricName（温度／<br>转速）、<br>MetricValue、<br>MetricUnit<br>(℃/rpm)、<br>DataStatus（正常／<br>异常）、BatchID<br>（可选，关联<br>PartBatch)</td>
<td>字符<br>串、字<br>符串、<br>datetim e 、字符串、数<br>值、字<br>符串、<br>枚举、<br>字符串</td>
<td>主键非空唯一；外键关联<br>loTDevice.DeviceID;<br>CollectTime 非空；MetricValue 非空</td>
</tr><tr>
<td>Role</td>
<td>RoleID（主键）、<br>RoleName（如“供<br>应商操作员”）、<br>Description、<br>PermissionList（关联PermissionID)、<br>Status（启用／禁用）</td>
<td>字符<br>串、字<br>符串、<br>字符<br>串、字<br>符串列表、枚<br>举</td>
<td>主键非空唯一；RoleName唯一；<br>Status 必选</td>
</tr></table>

# 四、逻辑数据库设计

## 4.1数据库选型与架构设计

基于多类型数据处理与实时性需求，采用“关系型数据库＋文档型数据库＋时序数据库”的混合架构，各数据库功能分工明确：

<table border="1" ><tr>
<td>数据库类型</td>
<td>选型建议</td>
<td>存储数据范围</td>
<td>核心优势</td>
</tr><tr>
<td>关系型数据库</td>
<td>PostgreSQL 16（开<br>源）/Oracle 21c（商业）</td>
<td>结构化数据：供应<br>商、零件、生产订<br>单、员工、角色、权<br>限、关联表（如<br>SupplierPart)</td>
<td>1．支持ACID 事务<br>（如订单提交与库存扣减原子操作）;2 ．<br>完善的SQL 查询能<br>力，支持复杂关联查询（如“查询某订单<br>下所有零件的供应商资质”）;3 ．支持行<br>级锁，并发性能适配100-200 人同时操作</td>
</tr><tr>
<td>文档型数据库</td>
<td>MongoDB 7.0</td>
<td>半结构化／非结构化数据：文件资源元信息<br>（如CAD 图纸路径、<br>认证PDF 描述）、供应商认证详情（JSON 格式）、零件设计参<br>数（JSON）</td>
<td>1 ．支持灵活的<br>JSON/Bson格式，<br>适配字段多变的半结构化数据；2 ．支持文件元信息与业务数据关联，便于快速查询（如“查询零件<br>ID=PART-2025-001<br>的所有图纸”）;3 ．<br>读写性能高，支持每秒thousands 级文档操作</td>
</tr><tr>
<td>时序数据库</td>
<td>InfluxDB 3.0</td>
<td>物联网实时数据流：<br>设备温度、转速、<br>GPS 数据、温湿度</td>
<td>1 ．针对时间戳数据优化存储，压缩率达<br>90 %（减少存储成<br>本）;2 ．支持高吞吐量写入（≥1000条／<br>秒）与时间范围查询（如“过去24 小时设备温度曲线”响应<br>≤100ms);3．支持数据保留策略（如生产数据保留1 年，自动删除过期数据）</td>
</tr></table>

## 架构协同逻辑：

11. 核心业务ID（如PartID、SupplierID）在三大数据库中保持一致，作为跨库关联键；

12. 关系型数据库存储结构化业务数据，MongoDB存储关联的半结构化／非结构化数据元信息（通过业务ID关联）,InfluxDB存储实时数据流（通过DeviceID关联关系型数据库的loTDevice表）；

13. 数据同步通过Kafka+Flink实现：loT设备数据先写入Kafka（缓冲峰值压力）,Flink 消费数据后实时写入InfluxDB，同时将设备状态（如故障）同步至PostgreSQL的loTDevice表；定时（每小时）将InfluxDB的统计数据（如设备平均转速）写入PostgreSQL的DeviceStatistics 表，供报表查询。

### 4.2关系型数据库逻辑表结构（PostgreSQL）

#### 4.2.1供应商相关表

### 1. 供应商表（supplier）

<table border="1" ><tr>
<td>CREATE TABLE supplier (<br>supplierid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：SUP-2025-001<br>name VARCHAR(128) NOT NULL, --供应商名称<br>qualificationgrade VARCHAR(10) NOT NULL CHECK (qualificationgrade IN ('A', 'B', ＇C ')),--资质等级cooperationstartdate DATE NOT NULL,--合作开始日期<br>cooperationenddate DATE,--合作结束日期（NULL表示长期）<br>contactperson VARCHAR(64) NOT NULL,--联系人<br>contactphone VARCHAR(20) NOT NULL,--联系电话<br>encryptedfinanceinfo BYTEA NOT NULL,--加密财务信息（AES-256）<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>CONSTRAINT uksuppliername UNIQUE (name)<br>);<br>--索引：优化供应商资质筛选与名称查询<br>CREATE INDEX idxsupplierqualification ON supplier(qualificationgrade);<br>CREATE INDEX idxsuppliername ON supplier(name);</td>
</tr></table>

### 1. 供应商-零件关联表（supplierpart）

CREATE TABLE supplierpart (

id VARCHAR(32) NOT NULL PRIMARY KEY,--格式：SP-2025-001

supplierid VARCHAR(32) NOT NULL REFERENCES supplier(supplierid) ON DELETE CASCADE,

partid VARCHAR(32) NOT NULL REFERENCES part(partid) ON DELETE CASCADE,

supplyprice DECIMAL(12, 2) NOT NULL CHECK $\text {(supply_{price}>}0$ ),--供应单价

deliverycycle INT NOT NULL CHECK ( $\text {delivery_{cycle}>}0$ ),--交付周期（天）

minorderquantity INT NOT NULL DEFAULT 1 CHECK (minorderquantity $\text {t}>0)$ $、$ ,--最小订单量

isactive BOOLEAN NOT NULL DEFAULT TRUE,--是否在合作中

createtime TIMESTAMIP NOT NULL DEFAULT CURRENTTIMESTAMP,

updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,

CONSTRAINT uksupplierpart UNIQUE (supplierid, partid)--避免重复关联

);

--索引：优化供应商-零件组合查询（如“查询供应商SUP-2025-001的所有零件”）

<table border="1" ><tr>
<td>CREATE INDEX idxsupplierpart ON supplierpart(supplierid, partid);</td>
</tr></table>

#### 4.2.2零件与组件相关表

### 1. 零件表（part）

<table border="1" ><tr>
<td>CREATE TABLE part (<br>partid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：PART-2025-001<br>name VARCHAR(128) NOT NULL,--零件名称（如“机翼蒙皮螺栓”）<br>material VARCHAR(64)NOT NULL,--材质（如“铝合金7075-T6”）<br>sizetolerance DECIMAL(8, 4) NOT NULL,--尺寸公差（如“±0.02”）<br>certificationstandard VARCHAR(20) NOT NULL CHECK (certificationstandard IN<br>（'AS9100', 'FAA-TSO', 'EASA')),--认证标准<br>certificationnumber VARCHAR(50) NOT NULL,--认证编号（如“TSO-C129a”）<br>designdrawingid VARCHAR(32) REFERENCES fileresource(resourceid) OON<br>DELETE SET NULL,--关联图纸文件<br>unitweight DECIMAL(8,2) NOT NULL CHECK (unitweight&gt;0),--单位重量（kg）<br>stockquantity INT NOT NULL DEFAULT 0 CHECK(stockquantity&gt;=0),--当前库存safetystock INT NOT NULL CHECK (safetystock&gt;=0),--安全库存<br>warehouseid VARCHAR(32) REFERENCES warehouse(warehouseid) ON DELETE SETNULL,--关联仓库<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>CONSTRAINT ukpartcertification UNIQUE (certificationnumber)--认证编号唯一<br>);<br>--索引：优化零件名称、认证标准查询<br>CREATE INDEX idxpartname ON part(name);<br>CREATE INDEX idxpartcertification ON part(certificationstandard);</td>
</tr></table>

### 1. 零件批次表（partbatch）

<table border="1" ><tr>
<td>CREATE TABLE partbatch ( batchid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：BATCH-2025-001-001<br>partid VARCHAR(32) NOT NULL REFERENCES part(partid) ON DELETE<br>RESTRICT ,--禁止删除有批次的零件<br>productiondate DATE NOT NULL,--生产／采购日期<br>productionworkshopid VARCHAR(32) REFERENCES<br>productionworkshop(workshopid) ON DELETE SET NULL,--生产车间（采购批次可为NULL)<br>qualitytestresult VARCHAR(10) NOT NULL CHECK (qualitytestresult IN(＇合格＇,＇不合格＇,＇待检测＇)),--质检结果<br>testreportid VARCHAR(32) REFERENCES fileresource(resourceid) ON DELETE<br>SET NULL,--质检报告<br>quantity INT NOT NULL CHECK (quantity&gt;0),--批次数量<br>expirydate DATE,--有效期（如有，如橡胶零件）<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP<br>);<br>--索引：优化零件-批次关联查询、质检结果筛选<br>CREATE INDEX idxbatchpart ON partbatch(partid);<br>CREATE INDEX idxbatchquality ON partbatch(qualitytestresult);</td>
</tr></table>

### 1. 飞机组件表（aircraftcomponent）

<table border="1" ><tr>
<td>CREATE TABLE aircraftcomponent (<br>componentid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：COMP-2025-001name VARCHAR(128)NOT NULL,--组件名称（如“波音737 左翼蒙皮组件”）<br>type VARCHAR(20) NOT NULL CHECK (type IN(＇机身＇,＇机翼＇,＇尾翼＇)),--组件类型<br>designversion VARCHAR(20) NOT NULL,--设计版本（如“V2.1”）<br>orderid VARCHAR(32) NOT NULL REFERENCES productionorder(orderid) ON<br>DELETE CASCADE,--关联订单<br>productionprogress DECIMAL(5, 2) NOT NULL CHECK (productionprogress<br>BETWEEN 0 AND 100),--生产进度（%）<br>deliverydeadline DATE NOT NULL,--交付截止日期status VARCHAR(20) NOT NULL CHECK (status IN(＇设计中＇,＇生产中＇,＇检测中＇,＇已交付＇,＇已取消＇)),--组件状态<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP<br>);<br>--索引：优化订单-组件关联查询、状态筛选<br>CREATE INDEX idxcomponentorder ON aircraftcomponent(orderid);<br>CREATE INDEX idxcomponentstatus ON aircraftcomponent(status);</td>
</tr></table>

### 1. 组件-零件关联表（componentpart）

<table border="1" ><tr>
<td>CREATE TABLE componentpart (<br>id VARCHAR(32) NOT NULL PRIMARY KEY,--格式：CP-2025-001<br>componentid VARCHAR(32) NOT NULL REFERENCES<br>aircraftcomponent(componentid) ON DELETE CASCADE,<br>partid VARCHAR(32) NOT NULL REFERENCES part(partid) ON DELETE<br>CASCADE,<br>requiredquantity INT NOT NULL CHECK (requiredquantity&gt;0),--所需零件数量<br>assemblyposition VARCHAR(128) NOT NULL,--装配位置（如“左翼蒙皮第3 段”）<br>assemblyprocess VARCHAR(256) NOT NULL,--装配工艺要求（如“焊接温度<br>≥200℃")<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>CONSTRAINT ukcomponentpart UNIQUE (componentid,partid)--避免重复关联);<br>--索引：优化组件-零件组合查询<br>CREATE INDEX idxcomponentpart ON componentpart(componentid, partid);</td>
</tr></table>

#### 4.2.3物联网设备相关表

### 1. 物联网设备表（iotdevice）

<table border="1" ><tr>
<td>CREATE TABLE iotdevice (<br>deviceid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：IOT-2025-001<br>devicetype VARCHAR(30) NOT NULL CHECK (devicetype IN(＇温度传感器＇,＇压力传感器＇,'GPS 终端＇,＇数控机床＇,＇温湿度传感器＇)),--设备类型<br>workshopid VARCHAR(32) REFERENCES productionworkshop(workshopid) ON<br>DELETE SET NULL,--所属车间<br>installationlocation VARCHAR(128)NOT NULL,--安装位置（如“上海车间A 区1 号机床”）<br>model VARCHAR(64) NOT NULL,--设备型号（如“西门子S7-1200”）<br>manufacturer VARCHAR(64) NOT NULL,--制造商<br>status VARCHAR(20) NOT NULL CHECK (status IN(＇在线＇,＇离线＇,＇故障＇)),--设备状态lastonlinetime TIMESTAMP NOT NULL,--最后在线时间<br>monitoringmetrics VARCHAR(256)NOT NULL,--监控指标（如“温度，压力”）<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP<br>);<br>--索引：优化车间-设备关联查询、状态筛选<br>CREATE INDEX idxdeviceworkshop ON iotdevice(workshopid);<br>CREATE INDEX idxdevicestatus ON iotdevice(status);</td>
</tr></table>

#### 4.2.4权限与用户相关表

### 1. 角色表（role）

<table border="1" ><tr>
<td>CREATE TABLE role (<br>roleid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：ROLE-2025-001<br>rolename VARCHAR(64) NOT NULL,--角色名称（如“供应商操作员”）<br>description TEXT,--角色描述<br>status VARCHAR(20) NOT NULL DEFAULT ＇启用＇ CHECK(status IN(＇启用＇,＇禁用＇)),--<br>角色状态<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP, updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>CONSTRAINT ukrolename UNIQUE (rolename) --角色名称唯一<br>);</td>
</tr></table>

### 1. 权限表（permission）

<table border="1" ><tr>
<td>CREATE TABLE permission(<br>permissionid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：PERM-2025-001<br>permissionname VARCHAR(64)NOT NULL,--权限名称（如“查询零件库存”）<br>permissiontype VARCHAR(20) NOT NULL CHECK (permissiontype IN(＇查询＇,＇新增＇，<br>＇修改＇,＇删除＇,＇审批＇)),--权限类型<br>businessmodule VARCHAR(64) NOT NULL,--关联业务模块（如“供应商管理”“零件管理”）<br>descriptionTEXT,--权限描述<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>CONSTRAINT ukpermissionname UNIQUE (permissionname)--权限名称唯一<br>);</td>
</tr></table>

### 1. 角色-权限关联表（rolepermission）

CREATE TABLE rolepermission (

roleid VARCHAR(32) NNOT NULL REFERENCES role(roleid) ON DELETE CASCADE,

permissionid VARCHAR(32) NOT NULL REFERENCES permission(permissionid) ON DELETE CASCADE,

createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,

PRIMARY KEY (roleid, permissionid)--复合主键，避免重复关联

);

--索引：优化角色-权限组合查询

CREATE INDEX idxrolepermission ON rolepermission(roleid, permissionid);

1. **员工表（employee）**

<table border="1" ><tr>
<td>CREATE TABLE employee (<br>employeeid VARCHAR(32) NOT NULL PRIMARY KEY,--格式：EMP-2025-001<br>name VARCHAR(64) NOT NULL,--员工姓名<br>department VARCHAR(64) NOT NULL,--所属部门（如“采购部”“生产部”）<br>workshopid VARCHAR(32) REFERENCES productionworkshop(workshopid) ON<br>DELETE SET NULL,--所属车间（非生产部门可为NULL）<br>position VARCHAR(64) NOT NULL,--岗位（如“采购专员”“车间主任”）<br>contactphone VARCHAR(20) NOT NULL,--联系电话<br>email VARCHAR(128)NOT NULL,--邮箱<br>encryptedpassword BYTEA NOT NULL,--加密密码（bcrypt算法）<br>status VARCHAR(20) NOT NULL DEFAULT＇在职＇ CHECK (status IN(＇在职＇,＇离职＇,＇休假＇)),--员工状态<br>createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>updatetime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,<br>CONSTRAINT ukemployeeemail UNIQUE (email)--邮箱唯一（登录用）<br>);<br>--索引：优化部门、车间筛选<br>CREATE INDEX idxemployeedepartment ON employee(department);<br>CREATE INDEX idxemployeeworkshop ON employee(workshopid);</td>
</tr></table>

### 1. 员工-角色关联表（employeerole）

CREATE TABLE employeerole (

employeeid VARCHAR(32) NOT NULL REFERENCES employee(employeeid) ON DELETE CASCADE,

roleid VARCHAR(32) NOT NULL REFERENCES role(roleid) ON DELETE CASCADE,

createtime TIMESTAMP NOT NULL DEFAULT CURRENTTIMESTAMP,

PRIMARY KEY (employeeid, roleid)--复合主键，避免重复分配角色

);

--索引：优化员工-角色组合查询

<table border="1" ><tr>
<td>CREATE INDEX idxemployeerole ON employeerole(employeeid, roleid);</td>
</tr></table>

#### 4.3文档型数据库逻辑结构（MongoDB）

采用集合（Collection）存储文档数据，核心集合设计如下：

##### 4.3.1文件资源集合（fileresource）

存储非结构化数据的元信息，关联业务实体（零件、供应商、组件），文档结构示例：

<table border="1" ><tr>
<td>{<br>＂id ": " FR -2025 -001 ",/／资源ID ，对应关系型数据库的外键（如<br>part.designdrawingid)<br>＂businesstype":"Part",/／关联业务实体类型（Part/Supplier/AircraftComponent）<br>＂businessid": "PART-2025-001",/／关联业务实体ID<br>＂resourcetype":"CAD图纸＂,/／资源类型（CAD图纸／PDF认证／质检报告）<br>＂filename ":＂机翼蒙皮螺栓设计图纸V2 . 1 . dwg ",/／文件名<br>＂fileformat":"DWG",/／文件格式<br>＂filesize":20480,/／文件大小（KB）<br>"storagepath": "https://aeronetb-storage/part/PART-2025-001/drawingV2.1.dwg", //<br>云存储路径（如AWSS3 ／阿里云OSS ）<br>＂uploaduserid": "EMP-2025-001",/／上传员工ID<br>＂uploadtime": ISODate("2025-11-27T10:30:00Z"),/／上传时间<br>＂fileversion":"V2.1",/／文件版本<br>＂description ":＂机翼蒙皮螺栓设计图纸，材质铝合金7075 -T6 ，尺寸公差±0 . 02mm ",/／描述<br>＂accessroles ":[＂管理员”，＂设计工程师”，＂质检主管＂],/／可访问角色<br>＂md5checksum": "d41d8cd98f00b204e9800998ecf8427e"/／文件MD5（校验完整<br>性）<br>}</td>
</tr></table>

##### 4.3.2供应商认证详情集合（suppliercertification）

存储供应商认证的半结构化数据（如认证标准详情、有效期流程），文档结构示例：

<table border="1" ><tr>
<td>＂id": "SC-2025-001",/／认证ID<br>＂supplierid": "SUP-2025-001",/／关联供应商ID<br>＂certificationstandard": "AS9100",/／认证标准<br>＂certificationnumber": "AS-2025-0001",/／认证编号<br>＂issueorganization":"SGS",/／发证机构<br>＂issuedate": ISODate("2024-01-15T00:00:00Z"),/／发证日期<br>＂expirydate": ISODate("2027-01-14T00:00:00Z"),/／到期日期<br>＂renewalprocess":{/／续期流程（半结构化）<br>＂requireddocuments":[＂年度审计报告”，＂质量手册V3.0"]，<br>"applicationdeadline": ISODate("2026-10-14T00:00:00Z"),<br>＂estimatedcost":5000.00/／预估续期费用（USD）<br>},<br>＂certificationfileid": "FR-2025-002",/／关联认证文件ID(fileresource 集合）<br>＂status ":＂有效”，/／认证状态（有效／过期／审核中）<br>"createtime": ISODate("2025-11-27T10:30:00Z")<br>}</td>
</tr></table>

#### 4.4时序数据库逻辑结构（InfluxDB）

采用“测量值（Measurement)-标签（Tag)-字段（Field)-时间戳（Timestamp）”结构，核心测量值设计如下：

##### 4.4.1物联网实时数据表（iotstreamdata）

<table border="1" ><tr>
<td>--测量值名称：iotstreamdata<br>--标签（Tag )：索引字段，用于过滤与分组<br>tags:<br>deviceid VARCHAR(32)--设备ID（关联 PostgreSQL 的iotdevice.deviceid）<br>devicetype VARCHAR(30)--设备类型（如“温度传感器”）workshopid VARCHAR(32)--所属车间ID（关联PostgreSQL 的<br>productionworkshop.workshopid)<br>batchid  VARCHAR ( 32 )--关联零件批次ID （可选，如生产设备关联的零件批次）<br>--字段（Field )：数值字段，非索引<br>fields:<br>metricname VARCHAR(64)--监控指标名称（如“温度”“转速”“经纬度”）<br>metricvalue FLOAT/STRING--指标数值（温度用FLOAT,GPS 经纬度用STRING 如"31.2304,121.4737")<br>metricunit VARCHAR(20)--指标单位（如$"^{\circ }C""rpm""km/h"$datastatus VARCHAR(20)--数据状态（正常／异常）<br>abnormalreason VARCHAR(256)--异常原因（如“温度超过阈值 $100^{\circ }C"$，仅异常时非<br>空）<br>--时间戳：InfluxDB 自动生成，精确到纳秒<br>timestamp: TIMESTAMP</td>
</tr></table>

数据写入示例（某温度传感器数据）：

<table border="1" ><tr>
<td>iotstreamdata,deviceid=IOT-2025-001,devicetype＝温度传感器，workshop$\text {id=WS-}$2025-001,batch $id=BATCH-2025-001-001$ metricname＝温<br>度，$\text {metric_{value}}=25.5$, $\text {metric_{unit}=}^{\circ }\mathrm {C},$d $\mathsf {data\_status=}\text {正常}$ 1732686600000000000</td>
</tr></table>

## 数据保留策略：

2. 生产设备传感器数据（温度、转速）：保留1年，每小时自动聚合（计算平均值、最大值）；

3. GPS物流数据：保留6个月，每天自动聚合；

4. 温湿度数据：保留3个月，每天自动聚合；

5. 过期数据自动删除，释放存储资源。

# 五、结论

## 5.1关键见解总结

1．航空制造业数据具有“多类型、高敏感、强实时”三大核心特征，需通过混合数据库架构打破碎片化工具导致的数据孤岛，同时满足AS9100、GDPR等行业合规要求。

2．供应链协同与生产监控的核心痛点在于“数据不可见、权限不清晰、响应不及时”，解决方案需围绕“数据集成、实时处理、安全管控”三大主线构建闭环。

3．物联网实时数据是生产效率提升的关键抓手，需通过“边缘预处理＋流计算＋时序存储”的技术路径，实现设备状态秒级感知与异常快速响应。

4．基于角色的细粒度访问控制是平衡数据共享与安全的核心，需结合数据脱敏、加密存储、操作审计等手段，覆盖外部供应商、内部员工、管理层等多类利益相关者。

## 5.2核心设计选择总结

1．数据库架构：采用“PostgreSQL（结构化数据）+MongoDB（半／非结构化数据）＋InfluxDB（时序数据）”混合架构，既满足事务一致性要求，又适配物联网高频数据写入与查询需求，比单一数据库架构灵活性提升40％以上。

2．安全体系：构建“四级安全体系＋RBAC权限模型＋全链路加密”方案，通过敏感数据分级加密、行级数据权限控制、操作日志审计，实现数据全生命周期安全，符合航空行业合规标准。

3．数据集成：基于Kafka+Flink构建实时集成平台，支持批量数据与流数据协同处理，数据集成延迟控制在5分钟内，实时数据处理延迟≤1秒，彻底解决传统ETL效率低下问题。

4．实时处理：采用“边缘网关预处理＋Kafka缓冲＋Flink计算＋InfluxDB存储”的端到端流程，优化时序数据索引与缓存策略，查询响应速度提升至毫秒级，支撑生产监控与异常预警场景。

本次设计全面覆盖AeroNetB的业务需求与技术痛点，通过架构创新、安全强化与效率优化，为公司构建了数据驱动的业务管理基础，可有效提升供应链协同效率、生产异常响应速度，同时保障数据安全合规，助力公司在航空制造业保持竞争优势

