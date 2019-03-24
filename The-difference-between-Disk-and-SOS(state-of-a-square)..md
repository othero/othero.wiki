# Introduction
Although othero.core.Disk class (Disk class) and othero.core.SOS class (SOS class) apparently represent the same concept, they actually represent different ones. In this article, I explain the difference between the two.

First of all, let's have a brief look at the two classes. They inherit Enum class and are treated as an enumeration. 

## class Disk(enum.Enum):
- DARK = enum.auto()
- LIGHT = enum.auto()

## class SOS(enum.IntEnum):
- DARK = 1
- LIGHT = -1
- BLANK = 0

# The purpose of introducing both Disk class and SOS class
As I found that with such an implementation comes some confusion between the concepts of SOS and DISK, however, I decided to use both of them because of their usefulness.

In the program, I express a state of a game (SOG) as a collection of states of squares (SOS), not a collection of disks. This is because by this measure I can properly represent the blank state of a square. I'll explain the reason in the following part:

Consider that only disk is involved. A disk can have one of the two states -- dark and light. With these two states, the three states of a square -- dark, light, and blank -- cannot be expressed, and we are forced to introduce another state for blank. The state should belong to a square. 

In summary, there are two states. One is for distinguishing dark from light, and the other is for disk-existence from emptiness. In other words, in these settings, sog would be a collection of a pair of two states. It looks a bit complicated.

When sos comes, it gets better. Since sos has three states, we can express a state of a square only with it. In these settings, sog is a collection of sos. It is less complicated and easier to understand. 

Though sos solves much of the problem, we still need Disk class for some situations. Let's say, functions like putDisk need a concept of a disk. Without it, the putDisk function would take sos for the color of a new disk to put. Remember sos can be blank and you'll notice that passing blank to the putDisk function is allowed and seemingly natural. This would be problematic, and thus, we need Disk class.

# The difference between the two
sos is a state while disk is a thing. sos should not be treated like stuff. For this purpose, use disk instead.

Explanatory examples:
- sog is a state and so is a collection of sos, not of disks, because a collection of things is also a thing. 
- Putting sos on a game board is nonsense, put a disk instead.