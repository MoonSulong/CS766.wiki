_Sulong Zhou, Linhong Lyu {szhou78, llyu8}@wisc.edu_

# Introduction
In this project, we propose to apply a hybrid classification method to process the medium resolution satellite imagery for land cover and land use change(LUCC) study.  

# Background
The interactions between the natural environment and human societies on earth have a long and complex history. Land use and cover change(LUCC) is one of many primary driving factors for the dynamic process. Land use shows how people exploit and utilize the landscape – whether for development, conservation, or mixed uses. Land cover data documents how much of a region is covered by forest, wetland, water or other land types. Since LUCC over time and space in response to evolving economic, social, and biophysical conditions, the study of LUCC is essential to better understand the impacts of the human-nature coupled changing system, such as sustainable development and climate change. 

# Results

2 classes                     =>         histogram   vs  RF

3 classes                     =>         dense nn vs cnn  vs RF 


model = tf.keras.models.Sequential([
  tf.keras.layers.Conv1D(64, 1, activation=tf.nn.relu, input_shape=(1, 7)),
  tf.keras.layers.Conv1D(64, 1, activation=tf.nn.relu),
  tf.keras.layers.Dense(64, activation=tf.nn.relu),
  tf.keras.layers.Dropout(0.2),
  tf.keras.layers.Dense(N_CLASSES, activation=tf.nn.softmax)
])

