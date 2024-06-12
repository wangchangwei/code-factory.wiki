# 代码生成对应参数说明

| 参数 | 说明 |
| --- | --- |
| ${g.codePackage} | 包名 |
| ${g.name} | 功能 |
| ${g.author} | 作者 |
| ${g.date} | 日期 |
| ${g.tableName} | 表名 |
| ${g.entityName} | 类名（大写驼峰） |
| ${g.lowerEntityName} | 小写驼峰 |
| ${g.underlineEntityName} | 小写下划线 |
| ${t.fields} | 字段集合
获取子项 for(field in t.fields) |
| ${field.chinaName} | 字段中文名 |
| ${field.comment} | 字段描述 |
| ${field.type} | 字段类型 |
| ${field.name} | 字段名 |
| ${field.notNull} | 1非空 |
| ${field.dictType} | 字典类型： 1 枚举 2 字典 3 列表 |
| ${field.dictName} | 字典名称 |
| ${field.showType} | 显示类型 |
| ${field.isQuery} | 是否查询，1否，2是 |
| ${field.isShowList} | 是否列表显示，1否，2是 |
| ${field.showType} | 文本、下拉、日期、单选 |
| ${field.queryModel} | 1等于、10区间 |
| ${field.notNull} | 1不为空，2可为空 |

