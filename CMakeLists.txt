cmake_minimum_required(VERSION 3.5)
idf_component_register(SRCS
                    "src/CRSFforArduino.cpp"
                    "src/SerialReceiver/SerialReceiver.cpp"
                    "src/SerialReceiver/CRC/CRC.cpp"
                    "src/SerialReceiver/CRSF/CRSF.cpp"
                    "src/SerialReceiver/SerialBuffer/SerialBuffer.cpp"
                    "src/SerialReceiver/Telemetry/Telemetry.cpp"
                    "src/hal/CompatibilityTable/CompatibilityTable.cpp"
                    INCLUDE_DIRS "src/."
                    REQUIRES "arduino-esp32" # Library requires Arduino
                    )

project(crsf_arduino)

