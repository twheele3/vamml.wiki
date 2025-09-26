# An overview of parameters and usage

### array_size
* int
* Default: 256

The size of output arrays, or XY-axis on voxel arrays.
### batch_size
* int
* Default: 8 

Total number of base shapes to generate.
### cal_image 
* str 

Name of calibration image in images folder.
* "cal_keyword": "cal", # Keyword to locate calibration image from filename
* "downsample_size": 64, # Size to downsample arrays to for difference testing
* "expt" : str # Experiment name, for record keeping and for generating base folder and pars file.
* "hole_count": 2, # Max number of holes per feature.
* "hole_margin": 0, # Margin to make holes inside main shape.
* "hole_pars": { # Misc generator parameters, how to generate holes in feature
*     "n": 4,
*     "r": 0.4
* },
* "hole_range": [10,60], # Range in pixels to randomize base hole diameter
* "image_cal": float, # Calibration of pixels/unit, where unit equates to voxel unit. Auto-determined by images.find_grid_dist
* "image_fits": {
*     "best_fit":int # Index of generated template shapes that best matches image
*     "transpose":bool-like # whether to transpose for fit
*     "mirror_key":bool-like # Whether to flip array on last axis
*     "rotation": float # value in degrees to rotate image
* } dict # Dictionary of image fitting parameters if Experiment.fit_images method was previously run. 
* "image_dict": dict # Dictionary for retrieving image name by index number 
* "kmean_group": [ # For auto-fitting image features, nearest kmean group by HSV value.
*     155.40568757,
*     153.75507468,
*     111.35401764
* ],
* "mask_shape": "circle", # Masking element to clip vs object radius
* "min_diff": 0.2, # Minimum fractional difference between different features. 
*                  # diff defined as sum(arr1 - arr2)/sum([arr1,arr2])
* "min_support": 1.0, # Minimum thickness of narrow points on feature, in voxel units.
* "min_support_kernel": # Derivative value of min_thickness (min_support / voxel_size / 2)
* "min_thickness": 0.1, # Minimum thickness in mm between any internal features and surface, in voxel units.
* "min_thickness_kernel": # Derivative value of min_thickness (min_thickness / voxel_size / 2)
* "obj_radius": 3, # Maximum object radius
* "obj_thickness": 1.25, # Z-thickness
* "processing_function": 'images.process_image' # (str) Name of function to call for image processing
*                                              # specs: input:(img_name, **kwargs)
*                                              # Output {'name':os.path.splitext(img_name)[1],
*                                              # 2D array of shape as img, dtype float }
* "random_seed": None, # Starting seed for generator
* "shape_method": "circle_deform", # Method to generate shapes. Available: ['circle_deform', 'rectangle_array','mixed']
* "shape_pars": { # Miscellaneous generator parameters to assemble shape arrays
*     "n": 6, # (int,list): Number of key vertices around unit circle, or length-2 list-like with range
*     "r": 0.7, # (float)[0,1]   :   Magnitude of perturbation
*     "cardinality":4
* },
* "shape_seeds": dict # Dictionary for retrieving shape seed for generator by index number 
* "skip_images": [], # List of images to skip, by index (see 'image_dict' when generated)
* "voxel_size": 0.025, # units/px 
* "working_diameter": 5.0, # Maximum feature diameter from array center.
* "z_offset":0.025, # Initial gap from base of voxel array to first feature.
* "z_pitch": 0.625, # Distance between features in final voxel array.