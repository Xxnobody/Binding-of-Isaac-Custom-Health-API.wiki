Custom Health API saves data for each player in a table consisting of several data types. A typical PlayerData is saved with the following attributes.

# RedHealthMasks
`HeartData[]`

RedHealthMasks contains an array of arrays that has all of the Red Health types stored as [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData). This array does not include Health Containers, see OtherHealthMasks below.

The data structure looks similar to this: 
`{ RedHealthMasks: [[{"Key":"RED_HEART","HP":2}, {"Key":"RED_HEART","HP":2}], [{"Key":"ROTTEN_HEART","HP":1}]], }`

# OtherHealthMasks
`HeartData[]`

OtherHealthMasks contains an array of arrays that has all of the Soul Health types stored as [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData).

The data structure looks similar to this: 
`{ OtherHealthMasks: [[{"Key":"EMPTY_HEART","HalfCapacity":false,"HP":0}, {"Key":"EMPTY_HEART","HalfCapacity":false,"HP":0}], [{"Key":"SOUL_HEART","HP":2},{"Key":"BLACK_HEART","HP":2},{"Key":"BONE_HEART","HalfCapacity":false,"HP":1}]], }`

# OverlayHealthMaskLayers
`HeartData[]`

OverlayHealthMaskLayers contains an array of arrays that has all of the Overlay Health types stored as [HeartDatas](https://github.com/Xxnobody/Binding-of-Isaac-Custom-Health-API/wiki/HeartData).

The data structure looks similar to this: 
`{ OverlayHealthMaskLayers: [[[{"Key":"ETERNAL_HEART","HP":1}]],[[{"Key":"GOLDEN_HEART","HP":0}]]]`