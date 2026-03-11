"""
Developer: Nakealius D. Ards
Date: 6 February 2026
Purpose: This application will allow the user to load one of two CSV files and
then perform histogram analysis and plots for select variables on the datasets.
"""
import sys
import pandas as pd
import matplotlib.pyplot as plt

# COMMUNITY TIP: Place Housing.csv and PopChange.csv in a "data/" folder.
# Contributors can replace these with their own datasets if desired.

# Load CSV Files into a DataFrame
housing_data = pd.read_csv("Housing.csv")
pop_change = pd.read_csv("PopChange.csv")

def welcome_prompt():
    """Display the Python Data Analysis App Welcome Banner"""
    print(18*'*' + " Welcome to the Python Data Analysis App " + 18*'*')

def exit_prompt():
    """Display the Python Data Analysis App Exit Banner"""
    print(18*'*' + " Thank you for using the Data Analysis App " + 18*'*')

def menu_selection():
    """Prompt the user to select Population CSV or Housing CSV"""
    welcome_prompt()
    while True:
        menu1_choice = input("Select the file you want to analyze:\n"
                                "1. Population Data\n"
                                "2. Housing Data\n"
                                "3. Exit the Program\n")
        if menu1_choice == "1":
            population_menu()
            break
        if menu1_choice == "2":
            housing_info()
            break
        if menu1_choice == "3":
            exit_prompt()
            sys.exit()
        else:
            print("Invalid Option, please try again.")

# Get Pop Apr 1 Data
pop_apr1_count = pop_change["Pop Apr 1"].count()
pop_apr1_mean = round(pop_change["Pop Apr 1"].mean(), 2)
pop_apr1_sd = round(pop_change["Pop Apr 1"].std(), 2)
pop_apr1_min = pop_change["Pop Apr 1"].min()
pop_apr1_max = pop_change["Pop Apr 1"].max()

# Get Pop Jul 1 Data
pop_jul1_count = pop_change["Pop Jul 1"].count()
pop_jul1_mean = round(pop_change["Pop Jul 1"].mean(), 2)
pop_jul1_sd = round(pop_change["Pop Jul 1"].std(), 2)
pop_jul1_min = pop_change["Pop Jul 1"].min()
pop_jul1_max = pop_change["Pop Jul 1"].max()

# Get Pop Change Data
pop_cp_count = pop_change["Change Pop"].count()
pop_cp_mean = round(pop_change["Change Pop"].mean(), 2)
pop_cp_sd = round(pop_change["Change Pop"].std(), 2)
pop_cp_min = pop_change["Change Pop"].min()
pop_cp_max = pop_change["Change Pop"].max()

def population_menu():
    # COMMUNITY TIP: Extend this menu to include additional population metrics.
    # Example: median, quartiles, or export results to CSV.
    """Display the Population Data Selection Menu"""
    while True:
        # Display the population menu options
        pop_menu_choice = input("You have entered Population Data:\n"
                                "Select the Column you want to analyze:\n"
                                "a. Pop Apr 1\n"
                                "b. Pop Jul 1\n"
                                "c. Change Pop\n"
                                "d. Exit Column\n").lower()

        if pop_menu_choice == "a":
            # Check for correct for Pop Apr 1 Data Pull
            # pop_apr1 = pop_change["Pop Apr 1"]
            print(f"\nYou selected Pop Apr 1\n"
                    f"The statistics for this column are:\n"
                    f"Count = {pop_apr1_count}\n"
                    f"Mean = {pop_apr1_mean}\n"
                    f"Standard Deviation = {pop_apr1_sd}\n"
                    f"Min = {pop_apr1_min}\n"
                    f"Max = {pop_apr1_max}\n"
                    f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Pop Apr 1 Column
            pop_change["Pop Apr 1"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Population on April 1")
            plt.show()
            # Display the population menu after displaying the histogram
            population_menu()

        elif pop_menu_choice == "b":
            # Check for correct for Pop Jul 1 Data Pull
            # pop_jul1 = pop_change["Pop Jul 1"]
            print(f"\nYou selected Pop Jul 1\n"
                    f"The statistics for this column are:\n"
                    f"Count = {pop_jul1_count}\n"
                    f"Mean = {pop_jul1_mean}\n"
                    f"Standard Deviation = {pop_jul1_sd}\n"
                    f"Min = {pop_jul1_min}\n"
                    f"Max = {pop_jul1_max}\n"
                    f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Pop Jul 1 Column
            pop_change["Pop Jul 1"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Population on July 1")
            plt.show()
            # Display the population menu after displaying the histogram
            population_menu()

        elif pop_menu_choice == "c":
            # Check for correct for Change Pop Data Pull
            # pop_cp = pop_change["Change Pop"]
            print(f"\nYou selected Change Pop\n"
                    f"The statistics for this column are:\n"
                    f"Count: {pop_cp_count}\n"
                    f"Mean: {pop_cp_mean}\n"
                    f"Standard Deviation: {pop_cp_sd}\n"
                    f"Min: {pop_cp_min}\n"
                    f"Max: {pop_cp_max}\n"
                    f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Change Pop Column
            pop_change["Change Pop"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Population Change")
            plt.show()
            # Display the population menu after displaying the histogram
            population_menu()

        elif pop_menu_choice == "d":
            menu_selection() # Return to the main menu
            break

        else: # Throw error for all other inputs
            print("\nInvalid Option, please try again.\n")

# Get Housing Age Data
housing_age_count = housing_data["AGE"].count()
housing_age_mean = round(housing_data["AGE"].mean(), 2)
housing_age_sd = round(housing_data["AGE"].std(), 2)
housing_age_min = housing_data["AGE"].min()
housing_age_max = housing_data["AGE"].max()

# Get Housing Bedrooms Data
housing_bedrms_count = housing_data["BEDRMS"].count()
housing_bedrms_mean = round(housing_data["BEDRMS"].mean(), 2)
housing_bedrms_sd = round(housing_data["BEDRMS"].std(), 2)
housing_bedrms_min = housing_data["BEDRMS"].min()
housing_bedrms_max = housing_data["BEDRMS"].max()

# Get the Housing Built Data
housing_yb_count = housing_data["BUILT"].count()
housing_yb_mean = round(housing_data["BUILT"].mean(), 2)
housing_yb_sd = round(housing_data["BUILT"].std(), 2)
housing_yb_min = housing_data["BUILT"].min()
housing_yb_max = housing_data["BUILT"].max()

# Get the Housing Rooms Data
housing_rooms_count = housing_data["ROOMS"].count()
housing_rooms_mean = round(housing_data["ROOMS"].mean(), 2)
housing_rooms_sd = round(housing_data["ROOMS"].std(), 2)
housing_rooms_min = housing_data["ROOMS"].min()
housing_rooms_max = housing_data["ROOMS"].max()

# Get the Housing Utility Data
housing_util_count = housing_data["UTILITY"].count()
housing_util_mean = round(housing_data["UTILITY"].mean(), 2)
housing_util_sd = round(housing_data["UTILITY"].std(), 2)
housing_util_min = housing_data["UTILITY"].min()
housing_util_max = housing_data["UTILITY"].max()

# Get the Housing Number of Units Data
housing_nunits_count = housing_data["NUNITS"].count()
housing_nunits_mean = round(housing_data["NUNITS"].mean(), 2)
housing_nunits_sd = round(housing_data["NUNITS"].std(), 2)
housing_nunits_min = housing_data["NUNITS"].min()
housing_nunits_max = housing_data["NUNITS"].max()

# Get the Housing Weight Data
housing_weight_count = housing_data["WEIGHT"].count()
housing_weight_mean = round(housing_data["WEIGHT"].mean(), 2)
housing_weight_sd = round(housing_data["WEIGHT"].std(), 2)
housing_weight_min = housing_data["WEIGHT"].min()
housing_weight_max = housing_data["WEIGHT"].max()

def housing_info():
    # COMMUNITY TIP: Add more housing attributes here (e.g., price, square footage).
    """Display the Housing Data"""
    while True:
        # Display the Housing menu options
        housing_menu_choice = input("You have entered Housing Data:\n"
                                "Select the Column you want to analyze:\n"
                                "a. AGE\n"
                                "b. BEDROOMS\n"
                                "c. YEAR BUILT\n"
                                "d. ROOMS\n"
                                "e. UTILITY\n"
                                "f. NUMBER OF UNITS\n"
                                "g. WEIGHT\n"
                                "h. Exit Column\n").lower()

        if housing_menu_choice == "a":
            # Check for correct for Housing AGE Data Pull
            # house_age = housing_data["AGE"]
            print(f"\nYou selected Housing Age Data\n"
                  f"The statistics for this column are:\n"
                  f"Count: {housing_age_count}\n"
                  f"Mean: {housing_age_mean}\n"
                  f"Standard Deviation: {housing_age_sd}\n"
                  f"Min: {housing_age_min}\n"
                  f"Max: {housing_age_max}\n"
                  f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Change Pop Column
            housing_data["AGE"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Housing Age")
            plt.show()
            # Display the population menu after displaying the histogram
            housing_info()

        elif housing_menu_choice == "b":
            # Check for correct for Housing BEDROOMS Data Pull
            # house_bedrms = housing_data["BEDRMS"]
            print(f"\nYou selected Housing BEDROOMS Data\n"
                  f"The statistics for this column are:\n"
                  f"Count: {housing_bedrms_count}\n"
                  f"Mean: {housing_bedrms_mean}\n"
                  f"Standard Deviation: {housing_bedrms_sd}\n"
                  f"Min: {housing_bedrms_min}\n"
                  f"Max: {housing_bedrms_max}\n"
                  f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Change Pop Column
            housing_data["BEDRMS"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Housing Bedrooms Data")
            plt.show()
            # Display the population menu after displaying the histogram
            housing_info()

        elif housing_menu_choice == "c":
            # Check for correct for Housing BUILT Data Pull
            # house_built = housing_data["BUILT"]
            print(f"\nYou selected Housing Year Built Data\n"
                  f"The statistics for this column are:\n"
                  f"Count: {housing_yb_count}\n"
                  f"Mean: {housing_yb_mean}\n"
                  f"Standard Deviation: {housing_yb_sd}\n"
                  f"Min: {housing_yb_min}\n"
                  f"Max: {housing_yb_max}\n"
                  f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Housing Built Year Column
            housing_data["BUILT"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Housing Built Year Data")
            plt.show()
            # Display the population menu after displaying the histogram
            housing_info()

        elif housing_menu_choice == "d":
            # Check for correct for Housing ROOMS Data Pull
            # house_rooms = housing_data["ROOMS"]
            print(f"\nYou selected Housing Rooms Data\n"
                  f"The statistics for this column are:\n"
                  f"Count: {housing_rooms_count}\n"
                  f"Mean: {housing_rooms_mean}\n"
                  f"Standard Deviation: {housing_rooms_sd}\n"
                  f"Min: {housing_rooms_min}\n"
                  f"Max: {housing_rooms_max}\n"
                  f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Housing Rooms Column
            housing_data["ROOMS"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Housing Rooms Data")
            plt.show()
            # Display the population menu after displaying the histogram
            housing_info()

        elif housing_menu_choice == "e":
            # Check for correct for Housing UTILITY Data Pull
            # house_util = housing_data["UTILITY"]
            print(f"\nYou selected Housing Utility Data\n"
                  f"The statistics for this column are:\n"
                  f"Count: {housing_util_count}\n"
                  f"Mean: {housing_util_mean}\n"
                  f"Standard Deviation: {housing_util_sd}\n"
                  f"Min: {housing_util_min}\n"
                  f"Max: {housing_util_max}\n"
                  f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Housing Utility Column
            housing_data["UTILITY"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Housing Utility Data")
            plt.show()
            # Display the population menu after displaying the histogram
            housing_info()

        elif housing_menu_choice == "f":
            # Check for correct for Housing NUNITS Data Pull
            # house_nunits = housing_data["NUNITS"]
            print(f"\nYou selected Housing Number of Units Data\n"
                  f"The statistics for this column are:\n"
                  f"Count: {housing_nunits_count}\n"
                  f"Mean: {housing_nunits_mean}\n"
                  f"Standard Deviation: {housing_nunits_sd}\n"
                  f"Min: {housing_nunits_min}\n"
                  f"Max: {housing_nunits_max}\n"
                  f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Housing NUNITS Column
            housing_data["NUNITS"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Housing Number of Units Data")
            plt.show()
            # Display the population menu after displaying the histogram
            housing_info()

        elif housing_menu_choice == "g":
            # Check for correct for Housing WEIGHT Data Pull
            # house_weight = housing_data["WEIGHT"]
            print(f"\nYou selected Housing Weight Data\n"
                  f"The statistics for this column are:\n"
                  f"Count: {housing_weight_count}\n"
                  f"Mean: {housing_weight_mean}\n"
                  f"Standard Deviation: {housing_weight_sd}\n"
                  f"Min: {housing_weight_min}\n"
                  f"Max: {housing_weight_max}\n"
                  f"The Histogram of this column is now displayed.\n")
            # Display the histogram of the Housing WEIGHT Column
            housing_data["WEIGHT"].hist(bins=15, edgecolor="black")
            plt.title("Histogram of the Housing Weight Data")
            plt.show()
            # Display the population menu after displaying the histogram
            housing_info()

        elif housing_menu_choice == "h":
            menu_selection()  # Return to the main menu
            break

        else:  # Throw error for all other inputs
            print("\nInvalid Option, please try again.\n")

def main():
    """Run the main method"""
    menu_selection()


main()

# TODO (Community Ideas):
# - Add option to export analysis results to CSV/JSON
# - Add GUI interface with Tkinter or PyQt
# - Integrate live housing/population datasets
# - Add statistical tests (correlation, regression)
