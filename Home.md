Welcome to the Origin wiki!

**起源**
起源试图将游戏核心功能分解为实体(entity),组件(component),行为(behavior),状态(state),部分灵感来源与entity-component-system对游戏系统的分解,但是起源更进一步使这些分层具备复用性和配置行，使游戏功能更灵活更易于扩展.

1.实体(entity)
entity可以看做是一个独立的id,用来标记实体所带表的物体.
entity依赖component,state.

2.组件(component)
component可以看做是entity的属性，类似于oo中的成员变量和类的关系.类只是人类用来概括事物的一种手段.而这种手段的本质就是对物体具备的属性和行为进行定义和区分.而在起源中,做为entity包含一个容器保存它所具备的component,component是可以动态添加和删除的,当然也可以依赖静态配置.
component可能会依赖entity以及state.理论上完美的结构中component是不会依赖entity的,因为这样会限制component的扩展,但在工程开发中或因便捷或因效率,component可以会一定程度上依赖entity.这是理论向工程的一种妥协.

4.行为(behavior)和状态(state)
behavior是一种操作,state是一种标记,behavior的操作生命周期应该是瞬间的,state用来的标记行为的生命周期
5.面向对象(oo)与entity-component-system(ecs)
树形的oo和扁平化的ecs是对软件结构的两种思考
/***wiki先写到这里了(4,5先立个标题和大纲以后来补)***/


