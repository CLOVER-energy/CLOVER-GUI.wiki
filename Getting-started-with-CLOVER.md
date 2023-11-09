This section builds on the assumption that you have successfully doSwnloaded and installed the CLOVER GUI application on your personal computer. If you haven't downloaded and installed the GUI application, go back to the section on installation and follow the steps there.

The getting-started guide will run you through the process of running a SSS of a community's energy demands over 20 years within CLOVER. Some of the settings and configuration options will be discussed, however, this section will aim to guide you through the process as quickly as possible. For a more detailed discussion of the various configuration options available, the Thorough Configuration section provides a more detailed outline.

## Launching the application

Launching the CLOVER application generates a splash screen with a progress bar, shown in Figure 3.1. This GUI is built on [tkinter](https://docs.python.org/3/library/tkinter.html), an open-source Python package for developing graphical user interfaces [available on GitHub](https://github.com/python/cpython/tree/3.12/Lib/tkinter). Whilst the GUI application is loaded into the tkinter environment, the splash screen displays, along with the progress of the loading.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/8e59c01d-3f2d-4bb6-942a-6dba5afbd821)

**Figure 3.1.** Splash screen displayed when loading the CLOVER graphical user interface (GUI). The progress bar runs through whilst the various screens within the GUI are loaded, finishing and closing once the application is fully loaded.

### Troubleshooting

It is unlikely that you will encounter an error at this stage. However, if the progress bar loops continuously, then there is an issue with your installation of the GUI application:

- If you have installed the application using the Python package manager, `pip`, then you are likely using the most-recent stable release of the application. You should [get in touch](mailto:cloverenergymodel@gmail.com) with the developers of the GUI software and report this issue.

- If you have downloaded the software from GitHub, then it is possible that you are using an unstable recent issue of the GUI and should report this issue on the [issues page](https://github.com/CLOVER-energy/CLOVER-GUI/issues).

---

## Main menu

Once loaded, you should be presented with the main-menu screen for the GUI. This is depicted in Figure 3.2. The version number of the software shown in Figure 3.2. is "5.2." This is the version of the CLOVER software package which is installed along with the GUI.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/7479da36-9d74-40ae-8a6b-8e7531445fad)
**Figure 3.2.** The main-menu screen for the GUI. The version of CLOVER installed is depicted alongside the application logo. The options available to the user are "New location," which creates a new CLOVER location, and "Load location," which lets a user load a pre-existing CLOVER case-study location.

As you navigate through the GUI application, you can return to the main menu at any time by using the home button, as shown in Figure 3.3. Clicking this button brings you back to the main-menu screen.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/d3581a19-e30b-4d51-85a2-b4cd5e9e541b)
**Figure 3.3.** The scenario screen in CLOVER (discussed in the configuration section) with the home button highlighted. Clicking the home button at any time brings a user back to the main-menu screen.

The options available on the main menu page, shown in Figure 3.2., are "New location" and "Load location." Fundamentally, CLOVER enables you to simulate and optimise energy systems. These are grouped into *locations*.

> **Location:** A *location* is a collection of energy-generation and -storage technologies, and households, businesses and public instutions which have associated electrical and clean-water loads, grouped into a single geographic location.

For each location, the demand, energy-generation technologies, and availability of the national grid network need to be defined and configured individually. Each location has a set number of *households* within the community.

> **Household:** A "household" is a unit within the c which has ownership of some devices. Intuitively, this can correspond to in-home devices, such as lightbulbs, dishwashers and laptops. The demands associated with a household are used to generate a stochastic load profile for the entire community in the location.

For each location that you wish to study, you need to create a new location. Once you've done this, you can load the location that you've previously made, configured, and studied. We'll start by looking at creating a new location.

---

## Creating a new location

Selecting the "New location" button on the main-menu screen brings you to the new-location screen. This is shown in Figure 3.4. For each location, there is some information that it doesn't make sense to change later on - the latitude and longitude, for instance, are fixed for any given location and a different set of coordinates would correspond to a different case-study location. This information is specified here:

Parameter | Description
​--- | ---
​Location name | The name to use for the location. This name will be fixed* once you set it, so it makes sense to choose one that is relevant to your case-study investigation and will help you to easily identify this case-study in the future.
​Latitude | The latitude of the location. This has positive values for degrees North and negative values for degrees South.
​Longitude | The longitude of the location. This has positive values for degrees East of the Greenwich meridian and negative values for degrees West.
​Time zone | The base time zone for your location, given relative to UTC.

**Table 3.1.** Parameters required when specifying a new location within CLOVER.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/0c26be18-4899-420f-ab44-0e1a272202b7)
**Figure 3.4.** The new-location screen. On this screen, a user can create a new location within CLOVER. The boxes cover the name of the location (here, "A rural-community case study"), the latitude and longitude of the community, and its time zone relative to UTC.

The GUI keeps all of your locations in a folder called `clover_locations` which sits within your home directory. Whether you are on a Mac, Windows PC or Linux machine, your locations will be within this same folder. Once you've made a location, you can go and investigate the "under-the-hood" input files and long-form output files. This is covered in more detail later in the user guide. For now, simply enter the parameters for the case-study community that you wish to study and click "Create." (If you don't have a case-study community in-mind, you can invent some values for now, or leave them all set to zero. You'll need to put something in the "Location name" box.)

## Loading an existing location

If you have already created a location, you can select the "Load location" button. This will generate a window with a drop-down menu from which you can select the location that you wish to study. This window is shown in Figure 3.5. You can access this window at any time later by selecting "Load" from the "File" drop-down menu in the menu bar.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/0fd91db3-b78b-45bd-b52d-82d71831bd46)
**Figure 3.5.** The load-location window. This window appears when a user selects the "Load location" option on the main-menu screen, or when they select "Load" from under the file tab in the menu bar. This window allows the selection of the case-study location from a list of available locations and provides a "Load" button to load the location.

### Troubleshooting

You may encounter difficulties when loading a location either that you've previously created or that you've been sent by another user of CLOVER.

#### Can't see your location

If the location you wish to load isn't listed, check that you've saved your location in the `clover_locations` directory in your home directory. This is a folder which is created by the GUI, so, if you've made a CLOVER location previously, you should be able to access this folder and check that your location is present here.

#### Progress bar loops

If the progress bar continuously loops once you press the "Load" button, then there is an issue with one of the files in your location. This is likely due to one of the inputs being inputted in an invalid format in the GUI. E.G., entering text in a field that requires a number. Whilst every effort is made in the GUI to catch these sorts of issues, problems like these can, regrettably, slip through the net. The best solution is to open your `clover_locations` folder and investigate the input files by hand, or to report this issue, along with a copy of your location, to the [clover development team](mailto:cloverenergymodel@gmail.com).

---

## Brief configuration

Once you've successfully created a new location or loaded an existing location, you'll be presented with the configuration screen where you can configure the *scenario* that you wish to run.

> **Scenario:** As with any project, there are some settings that a user is likely to want to change more often than others. Those settings which are changed more frequently, such as the availability of any given resource or the inclusion of specific types of demands, are referred to as *scenario settings* and are configured as part of a scenario.

The scenario screen is shown in Figure 3.6. Top-to-bottom through the screen:

- **Location name:** The name of your location, here, "Rural Case Study," is displayed at the top of the screen. A help icon next to your location name provides a reminder of the options available on this screen, without needing to consult the user guide, and the next steps you should take;

- **Configure, Simulate, Optimise:** These three tabs outline the options available. First, you should configure your location on the scenario screen displayed. Then, you can either run a *simulation*, using the simulate tab, or an *optimisation*, using the optimise tab;

> **Simulation:** An hourly energy-balance analysis of your system over the timeframe specified, along with a techno-economic analysis of its performance.

> **Optimisation:** Many simulations are run and the system which best meets the specific *optimisation criterion* (the target variable for the optimisation) given some *threshold criteria* (parameters which must meet or exceed certain values or conditions for a system to be considered suitable).

- **Power sources:** CLOVER allows you to consider various power-generation and storage services:

    - **PV:** Photovoltaic collectors as a source of renewable electricity,

    - **Battery:** Electrical batteries which can store excess PV production and use this to meet demand when the solar resource isn't available,

    - **Diesel:** Load-following diesel generators as a source of electricity,

    - **Grid:** A connection to a national-grid network. The reliability of the grid network can be specified to consider case-study locations with an intermittent supply.

    Each of these power sources can be toggled on or off using the blue toggles below the icons, shown in Figure 3.6. The power sources which are highlighted with blue drawings on a green background are those which are currently set to be present in the location, whilst those with a greyed-outline-only image are set to not be present.

    Individual types of power-generation technology can be configured. (E.G., lead-acid and lithium-ion batteries or mono- and poly-crystalline Silicon panels.) You can select which one you would like to consider in this scenario using the drop-down menus. You can use the drop-down menu below the grid to select the grid profile that you wish to use - more on this can be found in the Thorough Configuration pages**.**

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/18d30135-e3f5-40b6-8d08-cfd975c5b82c)
**Figure 3.6.** The upper half of the scenario screen within the CLOVER GUI showing options that can be configured. The toggling of power sources, and the selection of specific power-generation technologies, is shown here. The "Advanced settings" button enables the advanced-settings screen pop-up window to open, whilst the navigation buttons allow you to return to the previous screen.

For each of the power-generation technologies can be toggled on and off using the blue toggles below the icons. In the setup shown in Figure 3.6., solar PV and electrical batteries will be working in this scenario to provide electricity with the grid also supplying power. The nature of whether self- or grid-sourced electricity is prioritised is configured later down the scenario page. In Figure 3.6., the drop-down menus currently show that fixed-mounted-m-Si solar, lead-acid batteries and locations-specific grid availability are specified.

Scrolling down on the scenario screen, shown in Figure 3.7., reveals the full extent of the configuration options available:

- **Electricity demand:** The devices within CLOVER are grouped into categories which can be toggled on and off here:

    - **Domestic:** Typically, this category is used for loads which are based within a household, such as lights, laptops, phones etc.,

    - **Commercial:** Typically, this category is used for devices which are associated with commercial loads within the community, such as small-and-medium enterprises (SMEs), mills, workshops etc.,

    - **Public:** Typically, this category is used for devices which serve a public use within the community, such as health-centre and school loads as well as streetlights etc.

    The categories do not have to be used as suggested above: they are simply three ways of differentiating the devices and loads within your location. For [CLOVER 5.2](https://github.com/CLOVER-energy/CLOVER/tree/v5.2.0), there is currently no option to configure these categories and include your own definitions. If you need more loads, you [can raise a feature request](https://github.com/CLOVER-energy/CLOVER/issues/new?assignees=&labels=enhancement&projects=&template=feature_request.md&title=);

- **Other scenario settings:** Settings which it makes sense to configure and adjust more often than the detailed options that CLOVER provides can be adjusted here:

    - **Diesel threshold:** The backup *load-following diesel* generator threshold within CLOVER can be adjusted here and can take values from 0% (corresponding to 0% blackouts being permissible and therefore 100% uptime) to 100% (corresponding to 100% blackouts being permissible and hence and uptime which will vary based on the other assets available);

    - **Distribution network:** The network within the mini-grid which distributes power to the various users can either use alternating current (AC) or direct current (DC). This can be toggled here;

    - **Prioritise self generation:** When operating the mini-grid, power can either be drawn from solar PV and storage as a first point of call, with grid-derived electricity used as a backup source of power (useful in regions where the grid tariff is expensive or where the mini-grid will be used as backup connection), or it can be drawn primarily from the grid connection, with solar PV and battery storage providing a backup source of power to improve the reliability of the network.

> **Load-following diesel:** Diesel generators which are run to meet a deficit in demand at the point of the demand being required. I.E., under this regime of diesel-generator operation, the diesel generators kick in as a "last resort" to meet any demand which could not be met by either solar PV collectors directly supplying power, electrical storage providing electricity through the night, or the national grid network.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/9105e073-31a1-4faf-9bd3-06fbd66d3c2d)
**Figure 3.7.** The lower half of the scenario screen within the CLOVER GUI showing options that can be configured. The toggling of demand types (grouped into three categories: domestic, commercial and public), the configuration of the diesel generator (backup threshold, the type of the distribution network and whether power should be sourced from the grid or the mini-grid primarily are available to configure.

The "Advanced settings" button opens the detailed-settings window for configuring more precisely your setup. See the Thorough Configuration section for more information on this. For now, we'll leave all these values set as defaults. **NOTE:** The values in the advanced-settings window apply to both optimisations and simulations.

---

## Renewables.ninja

[Renewables.ninja](https://www.renewables.ninja/) is a web-based API for fetching solar PV and wind performance data based on reanalysis of datasets for any given location. CLOVER connects the renewables.ninja API to access the solar PV performance data (as well as various other climactic data sets) for the location that you're considering. In order to do so, you need to have registered with renewables.ninja for an *api key*, a string of numbers and letters that lets renewables.ninja uniquely identify each user that requests data from them in order to prevent their system being overloaded.

There are steps that need to be followed for you to configure your CLOVER-GUI install to correctly communicate with renewables.ninja:

1. Navigate to [renewables.ninja](https://renewables.ninja). From there, use the options in the top-right of the screen to either register for an account (Sign Up) or log in to your existing account if you have previously registered with renewables.ninja. This is depicted in Figure 3.8;

2. Once signed into your account, navigate to the "Profile" section of the main page. From there, you should be able to view your API key. This is shown in Figure 3.9, with the text "Token displayed here" written where you API key will be visible;

3. In the CLOVER GUI, navigate to the preferences dialog box under the edit menu. The location of the preferences menu is highlighted in Figure 3.10 with the dialog window displayed in Figure 3.11. From here, enter your API key in the box. You can close the window once you have done so, and your API key will be saved correctly. You can re-launch the dialog box

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/e08f7ba4-ce5b-4c0b-a4c5-810a96690a9c)
**Figure 3.8.** The [renewables.ninja](https://renewables.ninja) website with the sign-up and login buttons highlighted. These should be used for creating a new account or logging into an existing account.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/761edee5-898a-4752-b999-9515e41d1019)
**Figure 3.9.** The profile page on the [renewables.ninja](https://www.renewables.ninja/profile) website. From here, you can view your API key and generate a new key should you wish.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/fdbc8bd6-052c-4d0a-b31b-478225376999)
**Figure 3.10.** The preferences menu can be found under the edit menu in the menu bar in the top-left of the application. Launching this loads the general CLOVER-GUI preferences dialog box from any screen within the application.

Whilst you're entering your API key, there are a few other options available within the preferences window which are worth looking at briefly now:

- **System lifetime:** CLOVER's solar-PV performance calculation uses the satellite reanalysis data from renewables.ninja which we've just set up an API key for. To avoid fetching unnecessarilyunnecessarily large amounts of data, the performance profiles are only loaded for set number of years. The lifetime of the system effectively corresponds to the lifetime of the solar PV collectors that are installed;

- **Solar data start year:** This is the start year for fetching data from renewables.ninja. The slider allows you to set the start year to any of the allowed values for which data exists. Doing so will also adjust the end year so that only 10 years of solar data are fetched. (Fetching solar data from renewables.ninja is a time-costly process, impacted by renewables.ninja placing limits on the rate at which information can be fetched to prevent the free SAPI service from becoming overloaded. To minimise the impact that this data fetching has on the performance of CLOVER, only ten years of solar data are fetched;)

- **Solar data end year:** This is the end year for fetching data from renewables.ninja;

- **Theme:** The CLOVER GUI application provides two themes: "litera," a light-coloured theme, which is set by default, and "solar," a dark theme which is available in the drop-down menu.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/406142a5-5647-4b79-a4cb-82f10a2f65d9)
**Figure 3.11.** The preferences window within the CLOVER GUI. From here, you can enter your [renewables.ninja](https://renewables.ninja) API key, adjust the lifetime of the energy system that you wish to consider (which should exceed or equal the lifetime of your solar collectors), adjust the years of solar data on which you wish to base your analysis, and adjust the colour theme of the GUI: two themes are provided, "litera," a light theme which is set by default, and "solar," a dark theme.

The dark theme has been selected to provide better contrast for some users and to improve low-light and night-time working conditions for using the application. Whilst every effort has been made to ensure that the colour scheming is colourblind-friendly, should you encounter any issues whilst using the application, please don't hesitate to get in touch with the [CLOVER-GUI development team](mailto:cloverenergymodel@gmail.com).

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/e9eb23ea-c5b0-42fc-ab80-1374468b74e3)
**Figure 3.12.** The dark theme, "solar," running within CLOVER. The scenario screen is shown.

---

## Running a simulation

Once a location has been set up and the scenario screen is configured, it is possible to run CLOVER. The more detailed settings available in the "Advanced settings" window should be properly configured to properly represent your case-study location as some of the default settings provided are unlikely to be relevant to your specific location. Refer to the Thorough Configuration section for more information on these settings.

First, we should navigate to the "Simulate" tab in the middle of the screen. This brings us to the "Simulate screen," shown in Figure 3.13. From here, we are presented with a few parameters which we can tweak before simulating our energy system:

- **PV system size:** The capacity, in kWp, of solar PV collectors which are installed in the system. If PV panels are disabled on the scenario/configure screen, then this box will be greyed out;

- **Storage size:** The capacity, in kWh, of electrical batteries which are installed in the system. If electrical battery storage is disabled on the scenario/configure screen, then this box will be greyed out;

- **Simulation period:** The length of time for which to simulate the system in years;

- **Generate plots:** CLOVER provides several output files: the performance of the system at each hour for the simulation period, a summary `info_file.json` with high-level techno-economic results, and a series of plots to help you visualise the performance of your system. Whilst useful, these plots can quickly take up a large amount of hard-drive space. Here, you can toggle the generation of these plots on or off;

- **Output name:** The output files that CLOVER generates are saved into an output directory within your `clover_locations` directory. This directory name will contain the *timestamp*, the time at which you clicked the "Run Simulation" button and will be saved in your specific location's `simulation_outputs` folder for ease of access. However, should you wish to add more information, such as some information about the specific scenario that you are running in order to more easily distinguish the run in the future, you can input it here and will be added to the directory name;

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/61d3c471-5801-4497-8a56-e40cde61914a)
**Figure 3.13.** The simulate screen within CLOVER. The capacity of PV collectors and electrical battery storage can be adjusted here, along with the length of time for which to simulate the system. There are options available as well to adjust whether plots are generated and the name of the output directory into which simulation outputs and plots will be saved. (This output name will contain a timestamp.)

Once you've decided on the capacity of the various components to use, in Figure 3.13, 25 kWp of solar PV and 5 kWh of electrical storage have been chosen, and the length of the simulation period, set to 7 years in Figure 3.13, you can click "Run Simulation." Doing so will call to the CLOVER software package and request that a simulation for your location be run. You can view the progress of your simulation in the screen that's displayed. This is shown in Figure 3.17 below.

## Running an optimisation

As well as simulating the performance of given energy systems, CLOVER can determine the optimum system given some characteristics which need to be met as well as a target variable which needs to be minimised or maximised. Clicking on "Optimise" within the GUI application will display the optimisation screen. This screen is shown in Figures 3.14, 3.15 and 3.16.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/854f2cbe-ad2e-41b3-9ee6-02ca85e63cf1)
**Figure 3.14.** The optimisation screen from where optimisations within CLOVER can be launched. The first settings, determining the iteration length and number of iterations to consider, are shown.

The optimisation screen contains what, at first, may seem like a daunting number of parameters that can be adjusted. We'll go through, bit by bit, and build up an understanding of what's going on on this screen.

### Iterations

CLOVER optimises systems by allowing for multiple expansions of the capacity of the mini-grid energy-generation system. In this way, developers and mini-grid companies can install assets initially to meet some level of demand and then, at a later point in the operational lifetime of the system, expand the capacity of assets installed in order meet a growing demand. These periods between installations of additional capacity are called "iterations," at the beginning of which some capacity of PV collectors and battery storage is installed:

- **Iteration Length:** The length of the iterations, in years;

- **Number of iterations:** The number of iterations to consider as part of a single optimisation.

Combining the iteration length with the number of iterations gives us the amount of time for which the system will be operational and for which it will be optimised. An optimisation will occur at the start of each iteration to determine the optimal number of assets to install.

### Optimisation parameters

CLOVER works by investigating all systems within some space of available capacities. This region is specified by stating the maximum capacity of components that should be considered using the "PV max" and "Storage max" boxes shown in Figure 3.15. From here, CLOVER then searches in increasing increments specified by the "PV step" and "Storage step" boxes until a system is found that meets the requirements that you've stated. For example, if you specified that you wanted a system with no more than 5 kWp of PV and 5 kWh of storage, CLOVER would check whether this system met the conditions that you specified. If it didn't, it would continue to add increments equal to the step size parameters until it found a system that met the criteria you specified. This process is shown in Table 3.2.

⬇️ Storage / $\textsf{kWh}$ ➡️ PV / $\textsf{kW}_\textsf{p}$ | 5 | 10 | 15 | 20 | 25
--- | --- | --- | --- | --- | ---
25 | | | | | ✅ 
20 | | | | ✅  |
15 | | | ↗️ | |
10 | | ↗️ | | |
5  | ↗️ | | | |

**Table 3.2.** The optimisation process whereby CLOVER searches for the smallest suitable system that meets the requirements but which is larger than the maximum capacity inputs specified.

Once the smallest system that meets the requirements specified has been found, CLOVER then searches through a grid of available values. This process is shown in Table 3.3. The exact nature of this grid is determined by the "max," "min" and "step" parameters provided:

- **Step:** The resolution to use for this component. This determines the granularity of the search being used. Setting this smaller increases the resolution being considered, whilst setting it to larger values enables you to search for an optimum system over a larger space but will produce less-accurate results. **NOTE:** Setting this to an integer multiple of the capacity of your PV collectors will produce results which can then be interpreted in terms of a real system capacity to be installed;

- **Max:** This determines the starting point for the search. If the maximum system you have specified is sufficient to meet the requirements that you've specified, CLOVER will search for smaller systems than this, as shown in Table 3.3. If this system is not sufficient, CLOVER will search for the nearest system, going up in increments of step size units, which meets the requirements that you've specified. This process is shown in Table 3.2;

- **Min:** This determines the minimum value that CLOVER should consider.

⬇️ Storage / kWh ➡️ PV / kWp | 25 | 20 | 15 | 10 | 5
--- | --- | --- | --- | --- | ---
25 | ✅ | ✅ | ✅ | ✅ | ❌
20 | ✅ | ✅ | ✅ | ❌ |
15 | ✅ | ❌ | | |
10 | ❌ | | | |
5  | ❌ | | | |

​**Table 3.3.** The search process within CLOVER: CLOVER starts from the smallest suitable system found (if the largest system specified was insufficient) or the system specified using the maximum parameters specified. CLOVER then searches for systems of decreasing capacity, identifying those which meet the requirements, and not investigating further when a system is insufficient.


These "max," "min" and "step" values for the PV and battery-storage capacities are shown in Figure 3.15. They are grouped under the header "Optimisation parameters." For now, if you're starting with the default values, it's fine to leave these as they are set within the GUI and the process of an optimisation shouldn't take too long. When investigating your system, it makes sense to consider the granularity of information you need as well as whether there is any existing capacity (to form a minimum) or limits on funding or space (to form a maximum value).

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/52521683-9aca-4f84-b778-0cc8cff4db03)
**Figure 3.15.** The optimise screen within CLOVER with the optimisation parameters (the minimum, maximum and step size for the PV collectors and electrical storage).

### Optimisation criterion

The optimisation criterion, visible in Figure 3.15, is the target criterion which should be either maximised or minimised. A list of values that can be considered are available in the drop-down menu and are discussed in more detail in the Optimisations section. For now, we can set it to "Minimise" and "LCUE" to set CLOVER to minimise the levilised cost of used electricity within the system.

It's important to consider, not only which variable you wish to target, but whether you wish to investigate maxima or minima. For example, minimising the uptime would give you the least-reliable systems that met some criteria, such as ensuring that a certain amount of emissions were reduced. Alternatively, maximising the uptime, subject to some budgetary constraints might produce the largest and most-reliable system which did not exceed a budget allocated for the mini-grid system.

### Threshold criteria

As well as a target criterion (the optimisation criterion), which is set to be either minimised or maximised, there is scope to set various *threshold criteria*.

> **Threshold criteria:** Criteria which need to be met in order for a system to be considered sufficient. Systems that don't meet the threshold criteria, even if they result in a better value of the optimisation criterion, will not be considered as the optimal system. I.E., threshold criteria must be met.

These threshold criteria can be included (or not), with multiple possible criteria being configured under the "Threshold criteria" heading. This is shown in Figure 3.16. A single criterion, "Unmet energy fraction," is depicted, along with the value of "5.0." This criterion means that systems will only be considered sufficient if less than 5% of the energy demand went unmet, i.e., more than 95% of the energy demand was met. This criterion can be deleted using the red "Delete" button to the right of the criterion value. Additional criteria can be added using the "Add threshold criterion" button.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/1991cdff-0441-45c8-8c1d-bac3ef87c769)
**Figure 3.16.** The optimisation screen, with threshold criteria visible. A button, "Add threshold criterion," can be used to add additional criteria. The available threshold criteria can be selected using the drop-down menu, with the value then entered in the box. Criteria can be deleted/removed.

Once you're happy with the configuration of your optimisation run - threshold criteria, optimisation criterion, optimisation parameters and iteration values - you can click "Run Optimisation" in order to launch the optimisation. This will produce the run screen, similar to that shown in Figure 3.17 but for an optimisation rather than a simulation.

---

## Monitoring progress

When CLOVER is running your optimisation or simulation, you can track the progress by following the green progress bar and viewing the output from the Python package in the terminal viewer. The view you'll be presented with whilst CLOVER runs is shown in Figure 3.17.

![image](https://github.com/CLOVER-energy/CLOVER-GUI/assets/8342509/c64f3daa-0c8f-4856-a360-d9cd5f1c9f15)
**Figure 3.17.** The "run screen" within th eCLOVER GUI application which is displayed whilst a simulation or an optimisation is running. A progress bar, along with help text (here, "Generating load profiles and fetching solar data") is visible, along with a stop button. The console output from `clover` is also shown above the navigation buttons.

The general progress is displayed with a green progress bar which gives an indication of the progress of the application through the various stages. For running optimisations, due to the unpredictable nature of the optimisation process, the time taken cannot be easily predicted. However, for simulations, the progress bar gives a fairly good indication of the progress of the application.

Pressing the "STOP" button will terminate the current run of CLOVER. You can navigate back and forward int he application using the navigation buttons without needing to stop the process from running. Pressing "STOP" will cause the progress bar to go red.

If CLOVER successfully completes its analysis without any errors being encountered, then the "View outputs" button should turn green. Clicking this button will bring you to the output-viewing screen.

---

## Viewing outputs

When CLOVER has finished running, clicking the no-longer-greyed-out "View outputs" button will take you to the output-viewer screen. This screen is shown in Figure 3.18. Initially, you'll be presented with the results of the appraisal of the optimum system (if carrying out an optimisation) oir or the simulated system (if you carried out a single simulation). These values are listed in a table, with the parameter names in the left-hand column and their corresponding values.


**Figure 3.18.** The output viewer within the GUI. The left-hand pane enables selection of the output for viewing which is then displayed in the right-hand pane. The summary table for an example simulation for 25 kWp of solar PV and 25 kWh of electrical storage is shown.

The outputs as discussed in more detail in the Understanding Outputs section. Here though,, we'll take a look at a few of the key values within the analysis-results table which is initially displayed when opening the output-viewer screen:

- **LCUE:** The levilised cost of used electricity. This is calculated by dividing the total cost which was outlayed over the lifetime of the system (including both capital and ongoing maintenance costs) by the total amount of electricity that was consumed over the lifetime of the system (in this case, the period investigated),
​$\text{LCUE}=\frac{C_\text{capital}+C_\text{operational}}{E_\text{consumed}}$,
​where $C_\text{capital}$ is the total capital expenditure on the system, $C_\text{operational}$ is the total operational costs over the lifetime of the system, and $E_\text{consumed}$ is the total energy consumed over the lifetime of the system. The LCUE shown in Figure 3.18 is 12.462 $/kWh. This is an extremely high value, and it suggests that we've installed too much system capacity for the demand needed. We could either try a few values for the simulation inputs, or we could run an optimisation to find the system with the lowest LCUE in order to reduce this value; compared to the usual costs of providing electricity through mini-grids;

- **Blackouts:** Visible at the top of the "evaluated criteria" section, we can view the fraction of time for which the system was unable to meet demand. This value is `0.0`, which suggests that 100% of demand is being met. We can confirm this by looking at the *Unmet energy fraction*, the fraction of demand which went unmet, or the *uptime*, the fraction of hours for which demand was completely met, both of which are `1.0`, corresponding to 100% of demand being met.

For information on the other values not discussed here, look in the Understanding Outputs section.

---

## Summary

We've managed to create a new location within CLOVER, configure our scenario, and run a simulation or an optimisation (whichever you choose)! If anything about the process we undertook was unclear, first, give this section of the user-guide a re-read. If things are still unclear, then refer to the more detailed sections on Simulations, Optimisations and Understanding Outputs.

If everything in this section was clear, you can take a look at the Thorough Configuration section for more information and help in understanding the various input parameters that are available within the GUI and their impact on the system.

