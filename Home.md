## 当前算法
元胞自动机为基础的动态调度算法

## 初始化工作
* 构建整个地图的**有向图**

* 为每一辆车分配最短路径（Dijkstra），需要**计算**的信息包括：
1. Dijkstra规划出的下一结点编号
2. 当前小车到达下一结点的时间

* 完成分配第二短路径的函数（在删除原有下一结点的图中执行Dijkstra）

## 动态调度
假设共有**v辆小车(vehicle)，r条道路(road)，c个路口(cross)**，构建r个含有v个元素的List，每个List记录对应道路的当前车辆状况（List中的元素顺序对应车辆先后顺序，不可随意变动）

若小车处在起点位置，同一时刻有多辆小车从同一起点去往相同下一路口，需注意车道不足时将快车分配到慢车之前

**进入调度算法**

**Step1**:找到v辆车中到达下一结点时间最小值timeToNextMin

**Step2**:所有小车到达下一结点的时间均减去timeToNextMin，vehicle.timeToNext -= timeToNextMin

**Step3**:对于每个路口，依次遍历（foreach crossTemp:crosses），若遍历完成，进入Step10，若crossTemp处有车到达，进入Step4，否则继续Step3的遍历

**Step4**:对于路口crossTemp处，删除所有以该路口为终点的小车（在List中delete node），进入Step5

**Step5**:对所有以该路口为终点的路段进行分析，同时处理每个路段到达该路口的第一辆车。设该路口与4条路段相连（2条路段与3条路段方法类似，这里说明最复杂的情况），记相连路段为road0 ~ road3，foreach roadi:road Step6。循环结束后进入Step9

**Step6**:若roadi对侧路段第一辆车car_roadi_0不需要直行或者对侧路段无车到达（即第一辆车不需要进入roadi），进入Step7。若roadi对侧路段第一辆车car_roadi_0需要直行（由Dijstra判定是否需要直行），修改该车**到达下一路口时间、下一路口编号、所处路段编号**（修改方式需要考虑是否分配第二短路径的情况以及多车道的情况），并将car_roadi_0后与car_roadi_0同时到达该结点的第一辆车置为新的car_roadi_0（通过修改List结点实现）进入Step6。

**Step7**:若roadi右侧路段第一辆车car_roadi_1不需要左转或者右侧路段无车到达（即第一辆车不需要进入roadi），进入Step8。若roadi右侧路段第一辆车car_roadi_1需要左转（由Dijstra判定是否需要左转），修改该车**到达下一路口时间、下一路口编号、所处路段编号**（修改方式需要考虑是否分配第二短路径的情况以及多车道的情况），并将car_roadi_1后与car_roadi_1同时到达该结点的第一辆车置为新的car_roadi_1（通过修改List结点实现）进入Step7。

**Step8**:若roadi左侧路段第一辆车car_roadi_2不需要右转或者左侧路段无车到达（即第一辆车不需要进入roadi），结束循环。若roadi左侧路段第一辆车car_roadi_2需要右转（由Dijstra判定是否需要右转），修改该车**到达下一路口时间、下一路口编号、所处路段编号**（修改方式需要考虑是否分配第二短路径的情况以及多车道的情况），并将car_roadi_2后与car_roadi_2同时到达该结点的第一辆车置为新的car_roadi_2（通过修改List结点实现）。

**Step9**:若当前路口仍有未分配车辆，进入Step5，否则回到Step3继续遍历下一路口

**Step10**:若当前List为空，算法结束，所有车辆全部到达目的地。否则进入Step1

**注：Step8没有跳转是因为，Step5中循环进入Step6，结束Step8后会自动进入下一次循环（太菜了，不是很会写文档）**
