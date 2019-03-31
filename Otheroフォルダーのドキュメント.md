# core/types.py

import enum

## class Direction(enum.Flag):
クラス変数UP,LOW,RIGHT,LEFT,UP_R,LOW_R,UP_L,LOW,Lを宣言しています。

## class SOS(enum.IntEnum):
クラス変数SOS.DARK,SOS(1).LIGHT(-1),SOS.BLANK(0)を宣言しています。

## class Disk(enum.Enum):
クラス変数Disk.DARK,Disk.LIGHTを宣言しています。

### def toSOS(disk):
Disk(色)をSOS(数字)に変更します。
例えば、引数がDisk.DARK(色)の場合、返り値はSOS.DARK(数字)となります。

# core/pos.py
from othero.core import types

__POS_STEPSで1ステップあたりの移動量(座標変化量)が決められています。~
例えば、types.Direction.UP   : (-1,  0),など。

### def advance_pos(pos, direction, nsteps=1):
現在のマスの位置(pos)、方向の値(direction)、ステップ数(nsteps)を与えると、次のマスの位置(pos)を返します。

### def is_in_board(pos):
現在のマスの位置がボード内にあればTrue、ボード外にあればFalseを返します。




