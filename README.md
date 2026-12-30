# Strategy F.C.

## Overview
Strategy FC is an immersive football management simulation that was made with the goal of being one of the most comprehensive football management games. The game features a custom club creation system and 5 full leagues with a structured hierarchy.

Mechanics such as the player morale system, player contracts and the match engine are simulated with mathematical models that factor in several weighted attributes, made to ensure a strategic and evolving experience. The user can interact with these systems by managing club operations through the menus, such as finances, training and tactic management, which all have their effect on different areas of the club and the matches.

## Technologies Used
This app was developed using Python and the Tkinter GUI module to create an effective and interactive display for the user. Tkinter was used for its simple built-in support with Python, the focus of the project was also much more on the backend to manage the various areas of the app and there was no need for any complex graphic design, therefore choosing a lightweight module such as Tkinter was more appropriate.

A double round-robin scheduling algorithm is used to simulate league matches that the user does not participate in. Match results are determined using a simplified algorithm that considers only the teams' attack and defense attributes, rather than the full set of factors used in user-controlled matches. This approach ensures the league remains realistic while maintaining fast simulation times. To validate the system, multiple full-season simulations were run to ensure a balance between realism and randomness, adding variety to the results.

Additional modules such as multithreading were used to optimise performance. The multithreading module allows tasks to run concurrently by including more threads ontop of the default main thread, allowing more complicated tasks to be performed quicker. This was especially useful for simulating days in the career as there were multiple background processes such as player development, training sessions and scouting that were concurrently happening in the background. Multithreading ensured a better user experience by increasing the speed of simulating.


## Goals and Purpose
This project's focus was on realistic football management, allowing the user to oversee various aspects of a club while incorporating their own management style. A key goal was to provide the satisfaction of achieving promotions, winning leagues and cup trophies, and growing a club, something I believe has been executed well.

This project was also a significant step in learning to manage larger codebases. It improved my grasp of modularisation, commenting, variable naming, and scoping, leading to more maintainable and efficient code that has shaped my future projects.


## Features
The app uses object oriented programming to create player objects for each of the players in your club aswell as players you scout and sign. Each player has a name randomly assigned that is based on their region, this means there will be a variety in names between players while ensuring consistency between the first and last names. Each player is also randomly assigned an overall rating which has a range decided by your teams rating when you start your career, and then the level of players you are able to scout later in the career. Many other attributes such as age, form, happiness and their preferred position are also part of the class.

Player overall ratings grow throughout the career based on factors such as form, age, and existing ability, with higher-rated players developing more slowly. The player class includes functions that dynamically recalculate a player's market value to reflect changes in their rating and age, ensuring a realistic and evolving transfer market. As players improve, they expect more game time to maintain their happiness and demand higher wages, requiring careful squad management and contract negotiations. This system ensures that squads remain dynamic, challenging users to balance player development, team morale, and financial constraints.

The match engine simulates football games by combining calculated team attributes aswell as the tactics of both teams, with elements of randomness to determine match outcomes. It processes the game minute by minute, including statistics such as possession and shots, factoring in team quality, player performance, and tactical setups to decide when goals or key events occur. This results in a dynamic simulation where the final score reflects both the strengths of the teams and the unpredictable nature of football, all while running concurrently with other game elements for a cohesive experience while giving the user control through tactical changes throughout the match aswell as substitutions for players.

## Conclusion
Strategy F.C. has overall met its goal of providing a comprehensive and immersive football management experience. Systems such as player dynamics, training, club finances and tactics challenge the user, reflecting the decision-making and strategy of managing a real club. The match engine evolves throughout the game, adapting to the user, and makes each opponent a different challenge, forcing the user to stay alert tactically and be ready to experiment. Optimisation techniques such as multithreading ensure the app runs smoothly despite the many background processes, and combined with the intuitive menu, helps prioritise the user experience

This project has not only enhanced my coding skills, particularly in modularisation, code readability and optimisation, but it has also deepened my understanding of game development. With its solid gameplay mechanics and attention to detail, Strategy F.C. provides a rewarding management experience that allows players to feel the highs and lows of running a football club.
