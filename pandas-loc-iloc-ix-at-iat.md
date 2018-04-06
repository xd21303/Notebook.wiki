loc iloc ix at iat 应用于 DataFrame

loc 按照标签查找  df.loc[:,'c':'d']

iloc 按照索引查找 df.iloc[:,0:2]

ix 既可以标签，也可以索引 df.ix[:,'c':'d']  或者 df.ix[:,0:2]

at 标签定位单元格  df.at['a', 'A']

iat 索引定位单元格  df.iat[0, 0]