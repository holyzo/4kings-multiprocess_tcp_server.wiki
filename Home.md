Welcome to the 4kings-multiprocess_tcp_server wiki!

4kings is Forking-Server.

TODO-LIST
- process daemon module
  -> The module monitorings process management module
- working process module
- process management module
  -> The module provides simple network inteface for parent-child process


test src
#-*- coding:utf-8 -*-
from multiprocessing import Process
from time import time

def getMSSec():
    return int(round(time()*1000))

def test():
    accum = 0

    for idx in range(0, 50000000):
        accum += idx

if __name__ == '__main__':
    startTime = getMSSec()

    test()

    endTime = getMSSec()

    elapseTime = endTime - startTime

    #print 'startTime=%d'%(startTime)
    #print 'endTime=%d'%(endTime)
    print 'elapseTime=%d'%(elapseTime)
