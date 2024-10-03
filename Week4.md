I used three main tests for this code. The first test was to check if the background color changed every minute. To do this, I used the condition if (m !== lastMinute) to detect when the minute changed. Once the minute changed, the background was updated, and I assigned the current minute to lastMinute to reset the check for the next loop. This allowed the color to change only once per minute. 

The second test was to confirm if a new raindrop was generated every second. I used the condition if (s !== lastSecond) to check when the second changed. When it did, a new raindrop was created, and the current second was assigned to lastSecond, ensuring the check reset for the next loop. 

The third test is to ensure one drop is generated per second. I used a for loop for (let i = raindrops.length - 1; i >= 0; i--) to make sure that a new raindrop was generated every second. This loop goes through each raindrop to make sure the timing is right, adding one new raindrop per second and keeping track of all the ones already on the screen.

![image](https://github.com/user-attachments/assets/d4492aeb-3ff6-43fa-b662-28c5188c7984)

Reading

John Durham Peters, Marvelous Clouds. Chapter: The Times and the Seasons 

I’m really interested in phenological clocks because they help people track and visualize seasonal biological events like plant blooming, fruiting, leaf fall, or animal migration throughout the year. Since the reading provides a lot of information comparing clocks and calendars: “A simpler contrast between calendars and clocks is that of magnitude and direction: a calendar deals with temporal units from the day on up; a clock deals with units smaller than the day, most fundamentally the hour" (Marvelous Clouds, 2015), phenological clocks link the calendar to real-time events, functioning just like a clock. I’ve been thinking about creating a personalized phenological clock that could track your own life experiences, such as documenting your travels or memorable moments that are important to you. It’s a great tool for people who like to plan or summarize their year, as you can see your entire itinerary or key events in one clock, representing a full year of your personal life cycle. You can also personalize it by month for even more detailed insights. 

![image](https://github.com/user-attachments/assets/43b6464b-bda9-45c5-a3db-7a1dcb94454c)

![image](https://github.com/user-attachments/assets/13a2535f-2c86-4029-a1c6-07d61ff0b04b)
The PhenoCam Network (provides real-time data through automated cameras to capture real-time images of plants and vegetation all year like when leaves grow, change color, and fall)



At the same time, John Maeda’s 12 O’Clocks really impressed me. One of the clocks displays two digital numbers from 00 to 50 to show the current time, with the white number representing the hours and the red one for the minutes. When I looked at it, I felt a strong sense of tension as time passed from second to second. It’s a great tool that makes me appreciate the value of time. 

![maeda-09 (1)](https://github.com/user-attachments/assets/19853182-a230-4e04-a41d-5af2935c1573)
