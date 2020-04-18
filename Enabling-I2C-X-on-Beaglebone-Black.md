**NOTE**: This version has been tested on Buildroot version **2019.05.x**

Steps similar to [Enabling UART on BBB](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Enabling-UART-on-BeagleBone-Black)


See the pull request at https://github.com/cu-ecen-5013/buildroot-assignments-base/pull/4 which shows the steps to enable I2C-1 on BeagleBone Black running bare Linux built using Buildroot as described below.


Similar steps as UART.


**Step 1:**

* Create a directory patches in base_external directory.

* Modify your buildroot configuration to set BR2_GLOBAL_PATCH_DIR(global path directory) to ../base_external/patches directory.

* Save configuration using save_config.sh present in project root directory.


**Step 2:**

* Create a directory linux in base_external/patches and place [this patch]() in it.


**Step 3:**

* Go into buildroot directory and run the following commands in order:

* make linux-dirclean

* make linux-patch


**Step 4:**

* Run build.sh present in project root directory.


**Proof:**

Before application of patch: 

![Before_I2C_1](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/blob/master/wiki_images/before_i2c.png)


After application of patch:

![After_I2C_1](https://github.com/cu-ecen-5013/final-project-akshita-bhasin/blob/master/wiki_images/i2c_after.png)
