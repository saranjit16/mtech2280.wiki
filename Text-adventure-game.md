1 import random 
2 
 
3 state = 0 
4 clues = 0 
5 # command = input("") 
6 # print("") 
7     # if (command == "exit"): 
8     #     break 
9 
 
10 while (True): 
11     if(state == 0): 
12         print("You are a detective.") 
13         print("Investigating a missing persons report.") 
14         print("it is said that this  could be tied in with a suspected trafficing case that started a few years back.") 
15         print("you find out there is a local shelter near by decide to check it out") 
16      
17         command = input("where do you want to go? ") 
18         if (command == "shelter"): 
19             print ("I think I'll start there.. ") 
20             state = 1 
21         elif (command == "exit"): 
22             break 
23         else: 
24             print ("I should go to the shelter first") 
25             state = 1  
26              
27     if (state == 1): 
28         print("You come to a building that has been used sort of as a shelter for abandonded and homeless children") 
29         print("you figure this would be a good first stop to find out more information as to her whereabouts") 
30         print("hmm.. where should I start?") 
31         state = 11 
32 
 
33     if (state == 11): 
34         command = input("investigate, think for a minute, go inside ") 
35          
36         if(command == "investigate"): 
37             print ("you decide to take a look around..") 
38             
39             subcommand = input("search or return ")  
40             if (subcommand == "search" or subcommand == "2"): 
41                 print("you take a walk around the building and notice a truck in the back.") 
42                 print("it has out of state plates and  all the rear windows are painted over.") 
43                 print("you head back to the front and decide to go inside.") 
44                 clues += 1 
45                 state = 11 
46             else: 
47                 print("you walk back to entrance.") 
48                 command = input("investigate, think for a minute, go inside ") 
49         if(command == "think for a min"): 
50             print("you stand outside for a bit looking through some notes.") 
51             print("the mother of the missing persons said that her daughter was planning on leaving town someday.") 
52             print("of course she didnt have any income or a job because she was only 16.") 
53             print("a man named Hue was also mentioned as one of her friends that she would usually hang out with.") 
54             clues += 1 
55         if (command == "go inside"):   
56             state =2   
57 
 
58     if(state == 2): 
59         print("as you look around, you notice they're all looking at you strange.") 
60         print("you see that none of the children are above the age of 18 here  it seems like they're all waiting for something") 
61         print("you come across a group standing in the middle of the hallway, maybe they might know somethingmore about this girl youre looking for.") 
62         state == 21 
63     if(state == 21): 
64         command = input("talk with group of kids or go through the back of the room ") 
65         if (command == "talk to group"): 
66              
67 
 
68             state == 22 
69 
 
70 
 
71         if (command == "go to the back"): 
72 
 
73             state == 23 
74 
 
75     if (state = 22): 
76         print("You ask the group a few questions and show a photo of the girl.") 
77         print("you find out the girl was here recently but she hasn't been around in the last few days.") 
78         print("you asked about someone named Hue and it seems he was seen with her as well.") 
79 
 
80     if (state = 23): 
81         print("you decide to go the back and see if you can find any one else that might know where something about this girl.") 
82         print(" you see a boy playing his game in the corner. he doesn't pay you any mind as you walk into the room.") 
83         print(" you show him the photo and asked if hes seen this girl but he continues to play his game.") 
84         print(" it seems he has lost so he's annoyed. He tells you he doesnt know where this girl is but that she was here recently, he figures that  ") 
