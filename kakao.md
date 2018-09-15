#1번
```py
def solution(record):
    answer = []
    #numb = len(record)
    arisu = []
    #make all table
    for word in record:
        first = word.split(' ')[0]
        uid = int(word.split(' ')[1][3:])
        
        if(first == 'Enter'):
            name = word.split(' ')[2]
            arisu.append([True, uid, name])
            for one in arisu:
                if(one[1] == uid):
                    one[2] = name
        elif(first == 'Change'):
            name = word.split(' ')[2]
            for one in arisu:
                if(one[1] == uid):
                    one[2] = name
        else: #Leave
            arisu.append([False, uid, name])
    #print arisu
    
    #make print words
    for line in arisu:
        temp = line[2]
        if line[0]:
            temp += '님이 들어왔습니다.'
        else:
            temp += '님이 나갔습니다.'
        answer.append(temp)
    return answer
```