## Week4


Code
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
