# -*- encoding: utf-8 -*-
"""
@File    :   StartSCDM.py
@Contact :   emac.li@cloudminds.com
@License :   (C)Copyright 2018-2021

@Modify Time      @Author    @Version    @Desciption
------------      -------    --------    -----------
2023/3/28 14:14   Emac.li      1.0         None
"""
ddfdfd
import sys
import csv
import os,json


# 解析Json文件
def GetJsonInf(JsPath):
    with open(JsPath, 'r') as fp:
        data = json.load(fp)
    return data


workdir = os.path.dirname(os.path.abspath(__file__))
# 获取Json中零件路径、冗余件文件路径、螺栓文件路径
JsonPath = os.path.join(workdir, "info.json")
JsonData = GetJsonInf(JsonPath)
GeometryPathList = JsonData["GeomPath"]
FilePath_wb = JsonData["FilePath_wb"]

DocumentOpen.Execute(GeometryPathList)

import os

filename_no_ext = os.path.splitext(os.path.basename(GeometryPathList))[0]
dirStr, ext = os.path.splitext(GeometryPathList)
modelpath = os.path.join(FilePath_wb, filename_no_ext + ".scdoc")

DocumentSave.Execute(modelpath)