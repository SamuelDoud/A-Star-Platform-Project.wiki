#Welcome to the Zen Garden Project wiki!

###Overview:
We propose to create a program that is able to generate the best possible Japanese zen gardens with a given set of objects as parameters. The gardens will be evaluated on a variety of criteria, including symmetry, simplicity, placement of various types and sizes of rocks, water, and plants. We want to then use A* algorithm to find the best possible combination(s). However, instead of looking for the lowest cost, we will be looking for the garden with the highest score possible. Since we might generate multiple gardens with similar final score, we will set a score as the threshold. Any garden generated that exceeds the threshold will be considered a success. We would also like to test a few different sets of parameters, modify and repeat the process and compare the differences.

###Process:
***Start***: Three team members serve different roles in the project: Implementer, Coordinator and Documentor. The coordinator first communicated with other group members and set up our first meeting. We agreed that we would start researching about the background knowledge of Japanese Zen Gardens. 

***First Meeting***: During the meeting, we discussed the concepts of the topic in depth, determined our goal for the project and finished the outline of our project proposal. 

Here is the link: <https://docs.google.com/document/d/1vuEtn2J5ero1eiwPmFu94v5g7EAgVv_Y0D2PFuIlvZ8/edit>.

We all acknowledged the fact that the descriptions and goals in the proposal were subjected to change depending on our progress and the potential obstacles we might encounter. With our implementer, we also discussed the details of the construction of the interface. Before our second meeting, we extended our research and had a much more specific understanding of the realistic design techniques for Japanese Zen Gardens.

Here is the link of the organized document for our research (sources included): https://docs.google.com/document/d/1FjRMz9OGoEkUJz1Oz2Qpxo_Fn25OMAYrvIXSn_e8eVo/edit#

***Second Meeting***: Regarding our design techniques of the Japanese Zen Garden, we relied heavily on the book "Japanese Garden Design" by Marc P. Keane, who is a landscape architect and writer based in Kyoto, also the first person in Japan to receiving a working visa as a landscape architect.

Based on our research, we then created a google sheet and added six rules about Zen garden design that we thought would be possible to implement with a computer. However, when we started writing pseudo code for the implementation, we ran into certain problems with some of the rules. We eventually decided to use "symmetry" and "triads" as the two standards of a garden. (We will explain this in more depth in the Design and Technical Details portion.)

Here is the link to the Zen Garden Scoring google sheet:
https://docs.google.com/spreadsheets/d/1i53arJrbuGwnGFAQtT7DP6LjUYzMb1DeJWwvUZdKGKA/edit#gid=0

The implementer started working on the interface. Soon we have base elements for the garden: gravel and rocks working in the interface.

***Third Meeting***: We started working on the algorithm that would assign a score for each garden regarding their state of symmetry and the triads. Considering applying A* to the project, we decided using path finding to generate streams on the gravel which is an important element of zen gardens. In order to determine the best positions of the rocks, the implementer suggested that we use a more customized genetic algorithm to run the program for a large number of times and select the top few gardens from the pool.

***Google Hangout***: Because of location and weather constrains, we used google hangout as a media of communication in multiple occasions outside of the three meetings listed above, where we would talk about potential algorithms and sharing our screens to show other group members how everything works.

***Final Meeting***: Presentation Day is coming soon, we set up our google slides during the meeting and discussed details about the content of the presentation. We also assigned different roles to present different portions of the project. We planned to meet again briefly for a final run through before the presentation day.

###Design and Technical Details:
* Classes (Objects):
* Resident: defines the structure of all the resident (content) in the garden, for example, the "Gravel" class and "Rock" class are both subclasses of the "Resident" class since a garden contains gravel and rocks. 
* Atom: defines each node in the grid garden.
* Neighborhood: partitions the garden into larger squares that contain atoms.
GardenEvaluator: establishing the utility function which provides a score for each garden that we generate.

We started by establishing three rocks in the garden and having gravel cover everywhere else that is not covered by the rocks. We planned to use a genetic algorithm to regenerate gardens and compare them to find the best one. We needed a systematic way of evaluating the gardens.

Evaluation Process:




###Limitations:
During our research about Japanese Zen Gardens and the implementations our program, we found many limitations of the mechanical process of "designing" a garden.

>Garden design, as is true of all the other Japanese arts, is not taught directly; instead, skills are “acquired” over the course of time spent working as an apprentice to a master, primarily by example rather than oral instruction (Keane 115).

The above concept of learning is influenced by Zen Buddhism which emphasizes learning by actions instead of words. Working as an apprentice and following a master is a significant part of the process of becoming a Zen Garden designer. Even if a machine is able to successfully generate gardens that follow all the rules, it will never be considered a master lacking the important learning experience.

>Keep close to heart the works of past masters and giving due respect to the opinions of the client, imbue the garden with your own taste.

Creativity is the biggest component of a design. A computer program is capable of generating patterns through analyzing countless examples. However, artistic inspirations are rarely logical. These inspirations define each artist's distinctive styles, and computers would probably never develop their own styles.

###Potential Exploration in the Future:
***2D into 3D:***
We now have the approximate floor plans of the gardens, which is actually far from visualizing a real garden.

***Rectangles into random shapes:***
The rocks that designers use for Japanese Zen Gardens are rocks from the nature and they all have different shapes. Our objects right now are only in rectangular shapes which are not ideal. 3D and creating random shapes for the rocks would give us a much more realistic visualization of the gardens.

***Expanding the parameter space:***
Currently, we only have rocks and gravels in the garden, which is normally not the case. There might be moss, stream, ponds, fences etc. and they all have different characteristics that need to be calculated. Expanding the parameter space requires the main function to be generic. We might need to restructure the entire program.