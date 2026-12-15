#Programmer: Jaime Badillo
#Program name:Assignment #10(Pipeline simulation)
#School:Daytona State College
#Pogram :E.E.T bachelor
#Date written:12/01/2025
#Purpose: Simulate pipeline pressure, petrolum viscosity, and safety status of oil in a pipeline.
# ======================================================================================

#---Variable----
#total_length:User input distance for the pipeline in kilometers.
#inlet_temp:User crude petrolem temperature leaving the pump.
#cooling_factor:Heat lost per kilometer
#Flow:User flow rate of the oil
#===========================================================================================

import pandas as pd             #  Import pandas to use the Data Library]
import numpy as np              #  Import numpy to use the Math Library]
import matplotlib.pyplot as plt #  Import matplotlib.pyplot to use the Plotting Library]
#==============================================================================================


#Function to simulate and map the sensors location in the pipeline
class PipelineSensor:
  def __init__(self, location_km, sensor_id):
        self.location_km = location_km # Stores the location in location_km
        self.sensor_id = sensor_id # # Stores the unique ID in sensor_id
#End of sensor_location function
#====================================================================================

# Create function with input & Tuple output
#Function to calculates viscosity and resulting pressure drop based on temperature
def calculate_fluid_physics(temp_c, flow_rate):

    # Viscosity Model: mu = A * e^(B * T)
   #Crude petrolum viscusity baseline : 456 Centipoise at 0 C
   # np.exp() calculates the natural exponential function (e^-x) to model thermal thinning
    viscosity = 436 * np.exp(-0.05 * temp_c)

    # Pressure Drop Model: P = Flow * Viscosity
    pressure_drop = flow_rate * viscosity


    return viscosity, pressure_drop
#End of calculate_fluid_physics function
#==========================================================================================



#Function to tell the user the state of the pipeline
def get_safety_status(pressure_val):


    if pressure_val < 20:#Tell the user conditions are great
        return "Normal"
    elif pressure_val < 50:#Tell the user conditions are on the edge
        return "Warning"
    else:
        return "*** Critical:Pipeline burts ***"#Tell the user the pipe fail,due to pressure
#End of get_safety_status function
#===========================================================================================

#Function to get user input,display simulated , calculated data and line graph
def main():

    print("--- Configure Pipeline Parameters ---")#Title
    while True:#While true loop
     try:
        # Ask the user to input values
        total_length = int(input("Enter total pipeline length (km): "))
        inlet_temp = float(input("Enter starting temperature (C): "))
        cooling_factor = float(input("Enter cooling factor (deg loss/km): "))
        flow = float(input("Enter flow rate (m^3/s): "))

        break

     except ValueError:#Check that the input user values are numerical
        print("Invalid input! Enter numerical values.")

    #-----------------------------------------------------------------------------

    data_log = []#Store data rows
    #------------------------------------------------------------------------


    # For loop to calculated crude oil and pipeline variables
    for km in range(0, total_length + 1, 5):

        # 1. Create a sensor object
        current_sensor = PipelineSensor(km, f"SNSR-{km:03d}")

        # 2. Calculate Temperature in linear cooling
        current_temp = inlet_temp - (km * cooling_factor)

        # 3. Call function to calculated viscusity and pressure

        visc, press = calculate_fluid_physics(current_temp, flow)

        # 4. Call function to determine pipeline risk status
        status = get_safety_status(press)

        # 5. Store data in a dictionary (row)
        data_log.append({
            "Sensor ID": current_sensor.sensor_id,
            "Distance (km)": km,
            "Temp (C)": current_temp,
            "Viscosity (cP)": visc,
            "Pressure (psi)": press,
            "Status": status
        })
    #----------------------------------------------------------------------------

    df = pd.DataFrame(data_log)# Convert the list of dictionaries into a pandas DataFrame
    # -----------------------------------------------------------------------------
    #User display
    print("                 --- Pipeline Simulation ---")#Ttile


    print(f"{'Distance':<10} | {'Temperature':<10} | {'Pressure':<10} | {'Status'}")#Subtitle
    print("-" * 70)

    # Iterating dataframe to print formatted text
    for index, row in df.iterrows():

        #Display the simulated and calculated data to the user in a table
        print(f"{row['Distance (km)']:<10} | {row['Temp (C)']:<10.1f} | {row['Pressure (psi)']:<10.2f} | {row['Status']}")
    #--------------------------------------------------------------------------------

    # Line graph
    plt.figure(figsize=(10, 6))#Size of the graph

    # Plotting Pressure vs Distance
    plt.plot(df['Distance (km)'], df['Pressure (psi)'], color='red', marker='o', label='Pressure (psi)')

    # Plotting Viscosity vs Distance
    plt.plot(df['Distance (km)'], df['Viscosity (cP)'], color='blue', linestyle='--', label='Viscosity')

    #Variables of the graph
    plt.title('Pipeline Safety Analysis: Pressure vs Viscosity')
    plt.xlabel('Distance (km)')
    plt.ylabel('Magnitude')
    plt.grid(True)
    plt.legend()

    # threshold line
    plt.axhline(y=50, color='black', linestyle='-', linewidth=2, label='Burst Limit')

    print("\nGenerating Analysis Plot...")#Display graph to the user
    plt.show() # Displays the graph
#End of main function
#=======================================================================================

#Call the main function
main()
#=======================================================================================

#End of the program
