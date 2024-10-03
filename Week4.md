I used three main tests for this code. The first test was to check if the background color changed every minute. To do this, I used the condition if (m !== lastMinute) to detect when the minute changed. Once the minute changed, the background was updated, and I assigned the current minute to lastMinute to reset the check for the next loop. This allowed the color to change only once per minute. 

The second test was to confirm if a new raindrop was generated every second. I used the condition if (s !== lastSecond) to check when the second changed. When it did, a new raindrop was created, and the current second was assigned to lastSecond, ensuring the check reset for the next loop. 

The third test is to ensure one drop is generated per second. I used a for loop for (let i = raindrops.length - 1; i >= 0; i--) to make sure that a new raindrop was generated every second. This loop goes through each raindrop to make sure the timing is right, adding one new raindrop per second and keeping track of all the ones already on the screen.

![image](https://github.com/user-attachments/assets/d4492aeb-3ff6-43fa-b662-28c5188c7984)

