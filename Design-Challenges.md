# Design Challenges

One of the big design challenges for this project is to allow playing on or off-line. I like this challenge because it really demands designing a good function API and inheritance tree, which isn't a trivial task given an overview of what each piece of the picture needs to accomplish:

|                     Task                   | Offline | Server | Client |
|:-------------------------------------------|:-------:|:------:|:------:|
| Maintain the master copy of the game state | :heavy_check_mark: | :heavy_check_mark: | :heavy_multiplication_x: |
| Display the game state via the browser DOM | :heavy_check_mark: | :heavy_multiplication_x: | :heavy_check_mark: |
| Use network operations to exchange events  | :heavy_multiplication_x: | :heavy_check_mark: | :heavy_check_mark: |

The presence or absence of the network separates the locality / implementation of event lifestages:

- request
  - creation
  - sending
  - receipt
  - validation
  - response
- change
  - enactment
  - dissemination
