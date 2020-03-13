# Hammering Gauge White-Box Test

In order to test the functionality of the hammering striker gauge to asserts whether the calculations developed to determine the quality of the hammered item, the Technical Director and Lead Engineer conducted a white-box test which can be seen in the table below.

Fortunately all tests passed which meant the mechanic developed worked as expected by both engineers.

## White-Box Test



|           |    Input                      |    Expected Outcome      |    Outcome         |
|-----------|-------------------------------|--------------------------|--------------------|
|    1.     |    Hit red x 4                |    Debug shit item       |    Shit item       |
|    2.     |    Hit amber x 4              |    Debug ok item         |    Ok item         |
|    3.     |    Hit green x 4              |    Debug good item       |    Good item       |
|    4.     |    Hit blue x 4               |    Debug perfect item    |    Perfect item    |
|    5.     |    Hit red x max hits         |    Debug shit item       |    Shit item       |
|    6.     |    Hit amber x max hits       |    Debug ok item         |    Ok item         |
|    7.     |    Hit green x max hits       |    Debug good item       |    Good item       |
|    8.     |    Hit red x 3, green x 2     |    Debug ok item         |    Ok item         |
|    9.     |    Hit red x 2, green x 3     |    Debug good item       |    Good item       |
|    10.    |    Hit red x 2, blue x 1      |    Debug ok item         |    Ok item         |
|    11.    |    Hit green x 1, blue x 2    |    Debug good item       |    Good item       |