
Most companies still use today the standard software provided by their battery testing equipment manufacturer. This provides some limitations for modern testing capabilities:

Most companies still rely on manual testing where a battery test engineer handles the process. This is prone to human error, and doesn't scale well when you have a large amount of channels and multiple battery testing equipment brands.
Automating test procedures requires companies to create and maintain their own code base for each test equipment they have. 
Our goal from this project is to standardize the way we interact with battery testing equipment by creating an open source library that includes the drivers of most battery testing equipment. 



## Main features

Standard configuration file ([Github Url](https://github.com/amplabs-ai/schema-mapping/blob/main/sampleConfig.yaml)) in YAML format which enables users to create their testing procedures.
A list of built-in drivers which handles the communication with the battery testing equipment.
Drivers always up to date with the newest APIs along with backward compatibility with older equipment versions.
Benefits

Using a single format, developers will be able to interact with cyclers easily. This will enable the creation of other tools that helps the automation of the testing process.
Companies won't have to worry about updating their libraries in case of any new firmware updates. We want to make sure that we constantly update our library.


## Current Status

Created the initial format of the standard configuration file
Developed an architecture that will enable us to easily add drivers for specific equipment
Integrated the Maccor plugin by using [pymacnet](https://github.com/BattGenie/pymacnet) from BattGenie


## Next Steps

Test the Maccor integration with live instruments
integrate [pycti](https://github.com/BattGenie/pycti) from BattGenie which will enable us to support Arbin instruments
Test with Arbin
Vote on the next driver to develop