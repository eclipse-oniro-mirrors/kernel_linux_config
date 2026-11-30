# Config<a name="EN-US_TOPIC_0000001102487950"></a>

-   [Introduction](#section11660541593)
-   [Composition of Config](#section28381947133910)
-   [Directory Structure](#section161941989596)
-   [Usage](#section1393789267)
-   [Build](#section19369206113115)
-   [Repositories Involved](#section1371113476307)

## Introduction<a name="section11660541593"></a>

The OpenHarmony Linux kernel is not a separate fork. It evolves on top of the upstream Linux LTS branches by backporting CVE fixes and OpenHarmony features to form the OpenHarmony common kernel baseline; vendors then apply their own board driver patches on top to complete adaptation. This repository stores the **defconfig** files of those kernels — in plain terms, the switch list that decides which kernel features are on and which are off.

Two baselines are actively maintained:

| Kernel | Directory | Platforms covered |
| --- | --- | --- |
| 5.10.y | `linux-5.10` | rk3568, hispark\_taurus, imx8mm, unionpi\_tiger, yangfan, qemu |
| 6.6.y | `linux-6.6` | hispark\_aifly, rk3568, rk3588 |

A legacy `linux-4.19` set is kept as well: arm32 only, with just the HiSpark Taurus small and standard defconfigs, no layered directories, and no updates since 2022.

Within the two active baselines the configuration is organized in five layers: `base_defconfig` (not overridable) → `type/` → `form/` (optional) → `chip platform/` → `product/` (optional), stacked in this order at build time with later layers overriding earlier ones. See [Composition of Config](#section28381947133910) for the meaning of each layer and the build parameter that selects it.

Recently added: the Linux 6.6 baseline with HiSpark AiFly (`hispark_aifly`) board configuration, rk3588 platform configuration with TEE multi-core support, and the QEMU minimal-system configuration (so the kernel can boot and be verified without real hardware).

For more information about the upstream LTS branches, visit the official kernel website: [5.10.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-5.10.y), [6.6.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-6.6.y); for the legacy branch see [4.19.y](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/log/?h=linux-4.19.y).

## Composition of Config<a name="section28381947133910"></a>

1. Common configuration file

	Config provides common configuration files for different systems:
	
	Standard system: **standard\_common\_defconfig**
	
	Small system: **small\_common\_defconfig**

2. Configuration files for open-source development boards

	Configuration file for the open-source development board Hi3516D V300 used in the standard system 

	Configuration files for the open-source development board HiSpark AiFly based on Linux 6.6: **arch/arm64\_defconfig** provides the basic 64-bit board configuration, and **arch/support\_defconfig** provides peripheral support, including HDF drivers, Wi-Fi/Bluetooth/NearLink, the Quectel EC20 4G module, MIPI display, and the GT911 touchscreen.

## Directory Structure<a name="section161941989596"></a>

```
kernel/linux/config
├── linux-4.19
│   └── arch
│       └── arm
│           └── configs
│               ├── hi3516dv300_small_defconfig       # Small-system defconfig of the open-source Hi3516D V300 development board from HiSilicon
│               ├── hi3516dv300_standard_defconfig    # Standard-system defconfig of the open-source Hi3516D V300 development board from HiSilicon
│               ├── small_common_defconfig            # Common defconfig of the small-system kernel
│               └── standard_common_defconfig         # Common defconfig of the standard-system kernel
├── linux-5.10
│   └── arch
│       └── arm
│           └── configs
│               ├── hi3516dv300_small_defconfig       # Small-system defconfig of the open-source Hi3516D V300 development board from HiSilicon
│               ├── hi3516dv300_standard_defconfig    # Standard-system defconfig of the open-source Hi3516D V300 development board from HiSilicon
│               ├── small_common_defconfig            # Common defconfig of the small-system kernel
│               └── standard_common_defconfig         # Common defconfig of the standard-system kernel
└── linux-6.6
    └── hispark_aifly
        └── arch
            ├── arm64_defconfig                       # 64-bit (arm64) defconfig of the open-source HiSpark AiFly development board
            └── support_defconfig                     # Peripheral support defconfig of the open-source HiSpark AiFly development board
```

## Usage<a name="section1393789267"></a>

1. Apply HDF patches.

	Apply the HDF kernel patches matching your kernel version. For details, see the method in **kernel.mk** in the **kernel/linux/build** repository.
	
	```
	$(OHOS_BUILD_HOME)/drivers/hdf_core/adapter/khdf/linux/patch_hdf.sh $(OHOS_BUILD_HOME) $(KERNEL_SRC_TMP_PATH) $(KERNEL_PATCH_PATH) $(DEVICE_NAME)
	```

2. Apply the chip driver patches.

	The following uses Hi3516D V300 as an example.
	
	Place the patches for the chip component in the corresponding path based on the path and naming rules for the patches of the chip component in **kernel.mk** in the **kernel/linux/build** repository.
	
	```
	DEVICE_PATCH_DIR := $(OHOS_BUILD_HOME)/kernel/linux/patches/${KERNEL_VERSION}/$(DEVICE_NAME)_patch
	DEVICE_PATCH_FILE := $(DEVICE_PATCH_DIR)/$(DEVICE_NAME).patch
	```

3. Modify the **config** file to build.

	Place the **config** file for the chip component in the corresponding path based on the path and naming rules of the chip component in **kernel.mk** in the **kernel/linux/build** repository.
	
	```
	KERNEL_CONFIG_PATH := $(OHOS_BUILD_HOME)/kernel/linux/config/${KERNEL_VERSION}
	DEFCONFIG_FILE := $(DEVICE_NAME)_$(BUILD_TYPE)_defconfig
	```
	
	> **Note**:
	>
	>In the OpenHarmony project build process, patches are installed after **kernel/linux/linux-\*\.\*** is copied. Before using the version-level build command of OpenHarmony, ensure that the **kernel/linux/linux-\*\.\*** source code is available.
	>
	>The kernel built is generated in the **kernel** directory under the **out** directory. Modify the **config** file based on the kernel built, and copy the generated **.config** file to the corresponding path in the **config** repository. Then, the configuration takes effect.

## Build<a name="section19369206113115"></a>
The following uses the Hi3516D V300 development board and Ubuntu x86 server as an example.

Perform a full build for the project to generate the **uImage** kernel image.

```
./build.sh --product-name Hi3516DV300              # Build the Hi3516D V300 image.
    --build-target build_kernel                    # Build the uImage kernel image of Hi3516D V300.
    --gn-args linux_kernel_version=\"linux-5.10\"  # Build the specified kernel version.
```

## Repositories Involved<a name="section1371113476307"></a>
<u>kernel\_linux\_config</u>
