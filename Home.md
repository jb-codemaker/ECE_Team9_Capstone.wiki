# ECE_Team9_Capstone
**AI teaching assistant.  Facial recognition and behavioral processing.**

# Elevator Pitch
Our sponsor, Christof Teuscher is an Alan Turing enthusiast and avid runner.  His proposal, “An AI-based Teaching Practices and Classroom Activities Tool to Improve Education” is an automated tool that must use AI to analyze student and teaching behaviors using a simple recording device, like a cell phone.  That analysis should include student interaction and presented teaching materials.  It may also consider the teacher's presentation style.  We must deliver a functional prototype using a cell phone to record and analyze full-length class sessions.  We also must deliver relevant documentation.  We expect to encounter COVID related collaboration issues and we are concerned about accidental feature creeping technological overreach.
## Description
This project will allow a user, such as a professor, to record their lecture and their student’s response to different moments within that lecture.  These recordings will be uploaded and processed. The user will receive a report back from this program that describes to them how their students responded to different moments throughout that lecture (description detailed in “Requirements”).  The user can then use this feedback to modify their future teaching behaviors to maximize student interaction or student attentiveness in accordance with their goals and repeat the analysis.
## Features
Our project must have the ability to receive and analyze one full-length class lecture recording from two perspectives.  These perspectives must include the professor with their presented materials and the student audience.  These recordings will be processed by a program that must be able to analyze those two recordings and produce a visualization, containing information outlined below, in a form where a non-technical user can glean informative feedback.  This feedback will describe the user’s teaching behavior across time and the commensurate effects of those changes on the student audience.

[[https://github.com/jb-codemaker/ECE_Team9_Capstone/blob/main/Image/Block.png]]

[Proposal Document](https://docs.google.com/document/d/1YcNP2XVLgDVtbruc-ptutkXsHnPfJws35ECDuVT-Fk0/edit?usp=sharing)

## Face Analyzer
Our face analyzer will analyze what students are doing in class. This will read the face directions of each student, including listening to a class, walking away, or being late. Typically, we define students who face the professor as paying attention. A student whose face faces elsewhere is defined as slacking. If a new student face appears while class is in progress, our analyzer will define that the student is late.

First, we list each students. Then, our program uses the key-points on a face to determine where the student is facing. The function then returns two points, one at he tip of the nose and the other in the direction of where the student is facing.
[[https://raw.githubusercontent.com/jb-codemaker/ECE_Team9_Capstone/8a79cd72c9209e5425a49ab1ac52534816ac9cb7/Image/pose.png]]

After it initializes students it then iterates through the students list. It then starts to analyze the next frame in the lecture. A function we used cuts down the image to only a region where the student was scene in the last frame and then finds the face from that cropped image to see if the student is still there. The image is cropped using the extended region and then searches for faces in that region. If there is more than one face then we append the student attention angle list with noise. If there is no face we say the student is absent from the frame and increment by 1 (if it reaches 10 then the student is removed from the list, this is to take into account a student moving from one side of the classroom to the other) lastly if the face is exactly 1 then we update the pose and student angle.
[[https://raw.githubusercontent.com/jb-codemaker/ECE_Team9_Capstone/8a79cd72c9209e5425a49ab1ac52534816ac9cb7/Image/cropped.png]]
Facial analyzer code finds all the faces in the image first. Then it iterates through the student list and places the two points. If the two points are inside the box it knows that the student is already accounted for. Otherwise it adds a new student.

This student will be found. this first shows that face points are not in the box so the student is not found yet. the second picture the points are in the box so the student is found and will then move onto the next face.
[[https://raw.githubusercontent.com/jb-codemaker/ECE_Team9_Capstone/8a79cd72c9209e5425a49ab1ac52534816ac9cb7/Image/student_not_found.png]]
This next image shows a student that showed up late. they were not in the last frame but they are in the current one. they will be added to the student list. If this happen after lecture starts, the student will count by late.
[[https://raw.githubusercontent.com/jb-codemaker/ECE_Team9_Capstone/8a79cd72c9209e5425a49ab1ac52534816ac9cb7/Image/will_not_be_found.png]]
[Face Analyzer code](https://github.com/jb-codemaker/ECE_Team9_Capstone/blob/student_class/src/face_analyzer.ipynb)

## Matters needing attention:
1. Please face the camera to students.
