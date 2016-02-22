### System requirements:
* Python version: 2.7.6
* Libraries needed:
   * networkx:     https://networkx.github.io/
   * matplotlib:   http://matplotlib.org/
   * scipy:        http://www.scipy.org/
   * Tkinter:      https://wiki.python.org/moin/TkInter
   * PIL:          https://pypi.python.org/pypi/Pillow/2.2.1
   * pympler:      https://pythonhosted.org/Pympler/
   * simpy:        https://simpy.readthedocs.org
   * sklearn:      http://scikit-learn.org/

If you add some new dependency, please add it in ConfigAndPackages/PackageFile in ImportModules list. We have a used Pybuilder (http://pybuilder.github.io/) as build tool. 

***
For Detailed Documentation:
 * Install Doxygen
 * navigate to doc folder
 * run in terminal: `doxygen doxygen_configfile`

***
Run main.py
 * with no arguments: The configuration would be according to [Config](https://github.com/siavooshpayandehazad/ScheduleAndDepend/wiki/Config) file. 
 * with '-GUI': Graphical User Interface would pop up for configuration. 
 * with '-CONF': run using a configuration file (config parser is still under dev.)
 * with '-UTEST': runs unit tests
 * with '-BENCHMARK': downloads and runs benchmarks!

***
**Important Note:** Make sure you have src/main/python added to your python paths!