# 光通信知识导航

## 知识骨架

1. [光通信基础与链路模型](fundamentals-and-link-model.md)：波长、功率、损耗、色散、噪声与链路分层。
2. [光收发器、调制与检测](transceivers-and-modulation.md)：直接检测、相干检测、调制格式及系统权衡。
3. [链路预算与主要损伤](link-budget-and-impairments.md)：功率预算、惩罚、余量与性能边界。
4. [光模块管理接口](optical-module-management-overview.md)：I²C、SFF/MSA、CMIS 的分层关系。
5. [标准体系查证导航](standards-landscape.md)：IEEE、ITU-T、OIF、MSA、SFF、CMIS。
6. [光模块生命周期与互操作](module-lifecycle-and-interoperability.md)：识别、初始化、运行、升级与兼容性。
7. [诊断与故障定位](diagnostics-and-troubleshooting.md)：从现象到层级、从证据到根因。

## 典型问题入口

- 链路不通或误码升高：先看[链路预算](link-budget-and-impairments.md)和[诊断方法](diagnostics-and-troubleshooting.md)。
- 主机无法正确管理模块：看[管理接口](optical-module-management-overview.md)和[生命周期与互操作](module-lifecycle-and-interoperability.md)。
- 不知道该查哪份规范：看[标准体系](standards-landscape.md)。

所有具体阈值、寄存器含义和兼容性结论均应回到适用版本的一手规范与受控产品资料。
