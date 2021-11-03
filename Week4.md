## Week4



Code1
```python

# 1级分析
# 查看INFO/WARN以及DATANODE种类
def level1(logArray,s):
    for item in logArray:
        s.add(item[4])

# 2级分析
# 查看dfs.DataNode$PacketResponder:下的子种类，进一步分类和提取模版


def level2DataNodePacketResponder(logArray):
    ls1 = []
    ls2 = []
    for item in logArray:
        if item[4] == "dfs.DataNode$PacketResponder:":
            if item[5] == "PacketResponder":
                ls1.append(" ".join(item[5:]))
            elif item[5] == "Received":
                ls2.append(" ".join(item[5:]))
            else:
                print(" ".join(item[5:]))

    print("----------------------------------------------------------------")
    for i in ls2:
        print(i)

# 2级分析
# 查看dfs.FSNamesystem:下的子种类，进一步分类和提取模版


def level2FSNamesystem(logArray):
    ls1 = []
    ls2 = []
    ls3 = []
    ls4 = []
    for item in logArray:
        if item[4] == "dfs.FSNamesystem:":
            if item[5] == "BLOCK*":
                if item[6] == "NameSystem.delete:":
                    ls1.append(" ".join(item[6:]))
                elif item[6] == "NameSystem.addStoredBlock:":
                    ls2.append(" ".join(item[6:]))
                elif item[6] == "ask":
                    ls3.append(" ".join(item[6:]))
                elif item[6] == "NameSystem.allocateBlock:":
                    ls4.append(" ".join(item[6:]))
                else:
                    print(" ".join(item[5:]))
            else:
                print(" ".join(item[5:]))
    print("----------------------------------------------------------------")
    for i in ls1:
        print(i)

# 2级分析
# 查看dfs.DataBlockScanner:下的子种类，进一步分类和提取模版
def level2DataBlockScanner():
    for item in logArray:
        if item[4] == "dfs.DataBlockScanner:":
            print(" ".join(item[5:]))


# 2级分析
# 查看dfs.DataNode$DataXceiver:下的子种类，进一步分类和提取模版
def level2DataNodeDataXceiver(logArray):
    ls1 = []
    ls2 = []
    ls3 = []
    ls4 = []
    for item in logArray:
        if item[4] == "dfs.DataNode$DataXceiver:":
            if item[5] == "Receiving":
                ls1.append(" ".join(item[5:]))
            elif item[6] == "Served":
                ls2.append(" ".join(item[5:]))
            elif item[6] == "exception":
                ls3.append(" ".join(item[5:]))
            elif item[5] == "Received":
                ls4.append(" ".join(item[5:]))
            else:
                print(" ".join(item[5:]))
    print("----------------------------------------------------------------")
    for i in ls4:
        print()
        print(i)

# 2级分析
    # 查看dfs.FSDataset:下的子种类，进一步分类和提取模版


def level2FSDataset(logArray):
    ls1 = []
    for item in logArray:
        if item[4] == "dfs.FSDataset:":
            if item[5] == "Deleting":
                ls1.append(" ".join(item[5:]))
            else:
                print(" ".join(item[5:]))
    print("----------------------------------------------------------------")
    for i in ls1:
        print()
        print(i)

    # 2级分析
    # 查看dfs.DataNode:下的子种类，进一步分类和提取模版


def level2DataNode(logArray):   
    for item in logArray:
        if item[4] == "dfs.DataNode:":
            print(" ".join(item[5:]))

def writeFile(logArray):
    basepath = r"/Users/junjieli/Desktop/semester/2021秋/软件工程/Project/Week2/log analysis.nosync/"
    f1 = open(basepath+"dfs.DataBlockScanner:.txt","a+")
    f2 = open(basepath+"dfs.FSDataset:.txt","a+")
    f3 = open(basepath+"dfs.PendingReplicationBlocks$PendingReplicationMonitor:.txt","a+")
    f4 = open(basepath+"dfs.DataNode$DataTransfer:.txt","a+")
    f5 = open(basepath+"dfs.DataNode$BlockReceiver:.txt","a+")
    f6 = open(basepath+"dfs.DataNode$DataXceiver:.txt","a+")
    f7 = open(basepath+"dfs.FSNamesystem:.txt","a+")
    f8 = open(basepath+"dfs.DataNode:.txt","a+")
    f9 = open(basepath+"dfs.DataNode$PacketResponder:.txt","a+")

    for item in logArray:
        if item[4] == "dfs.DataBlockScanner:":
            f1.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.FSDataset:":
            f2.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.PendingReplicationBlocks$PendingReplicationMonitor:":
            f3.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.DataNode$DataTransfer:":
            f4.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.DataNode$BlockReceiver:":
            f5.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.DataNode$DataXceiver:":
            f6.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.FSNamesystem:":
            f7.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.DataNode:":
            f8.write(" ".join(item[:])+"\n")
        elif item[4] == "dfs.DataNode$PacketResponder:":
            f9.write(" ".join(item[:])+"\n")
        else:
            print(" ".join(item[:]))
    f1.close()
    f2.close()
    f3.close()
    f4.close()
    f5.close()
    f6.close()
    f7.close()
    f8.close()
    f9.close()

if __name__ == "__main__":
    filePath = r"/Users/junjieli/Desktop/semester/2021秋/软件工程/Project/Week2/log analysis.nosync/HDFS.log"
    logArray = []
    s = set()
    with open(filePath, 'r') as f:
        count = 0
        for line in f:
            logArray.append(line.split())
            count+=1
            if count%1000==0: 
                level1(logArray,s)
                writeFile(logArray)
                # 清理内存
                logArray.clear()
            

    level1(logArray,s)
    writeFile(logArray)
    logArray.clear()
    for item in s:
        print(item)

    # level1(logArray)

    # level2DataNodePacketResponder(logArray)
    # level2FSNamesystem(logArray)
    # level2DataNodeDataXceiver(logArray)
    # level2DataBlockScanner(logArray)
    # level2FSDataset(logArray)
    # level2DataNode(logArray)
```



Code2
```python
import pandas as pd
import threading
from multiprocessing import Pool
import numpy as np
# 划分


def Partitioin(logFilePath):

    pathFormat = "/Users/junjieli/Desktop/semester/2021秋/软件工程/Project/Week3/partion.nosync/p{}.txt"
    with open(logFilePath, "r") as file:
        cnt = 0
        limit = 10000
        i = 0
        tmp = ""

        for line in file:
            cnt += 1
            tmp += line
            if cnt % limit == 0:
                f = open(pathFormat.format(i), "w")
                f.write(tmp)
                f.close()
                i += 1
                tmp = ""

        f = open(pathFormat.format(i), "w")
        f.write(tmp)
        f.close()
        i += 1
        tmp = ""
        return i

# pdPath只读

csvPath = r"/Users/junjieli/Desktop/semester/2021秋/软件工程/Project/Week2/anomaly_label(1).csv"
df = pd.read_csv(csvPath, header=0, sep=",")

def extract(i):
    print(i)
    logFilePath = "/Users/junjieli/Desktop/semester/2021秋/软件工程/Project/Week3/partion.nosync/p{}.txt".format(
        i)

    writePath = "/Users/junjieli/Desktop/semester/2021秋/软件工程/Project/Week3/resSet.nosync/result{}.txt".format(
        i)
    count = 0
    res = ""
    limit = 10
    with open(logFilePath) as logFile:
        for line in logFile:
            for j in range(len(df)):
                if df["Label"][j] == "Anomaly" and line.find(df["BlockId"][j]) != -1:
                    print("find anomaly")
                    count += 1
                    res += line
                    if count % limit == 0:
                        targetFile = open(writePath, "a+")
                        targetFile.write(res)
                        res = ""
                        targetFile.close()
                    break
    targetFile = open(writePath, "a+")
    targetFile.write(res)
    res = ""
    targetFile.close()


if __name__ == '__main__':
    
    # df["BlockId"] df["Label"]
    logFilePath = r"/Users/junjieli/Desktop/semester/2021秋/软件工程/Project/Week2/log analysis.nosync/HDFS.log"
    fileNum = Partitioin(logFilePath)

    # concurrent
    ls = np.arange(fileNum)

    with Pool(5) as p:
        p.map(extract,ls)

```
