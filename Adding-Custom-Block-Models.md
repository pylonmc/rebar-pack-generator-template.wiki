> [!IMPORTANT]  
> Make sure you have completed [getting started] before going any further!   
> All pages from this point onward involve editing your own pack repository & assets.    
> You should also have a good understanding of [vanilla block state definitions]    
> Especially if you are trying to do rebar blocks that utilize block states

> [!NOTE]
> I'd also recommend having read [adding custom item models]    
> Before starting with this.

## Understanding Rebar Block Textures
Just like rebar items all rebar blocks have a custom id, formatted as `<namespace:key>`, which might look like `pylon:hydraulic_press`, just like when you are giving rebar items custom textures, you read this id in the custom model data of an item.

Now, there are 2 ways you can give custom block models to rebar blocks, and which way you use will depend on the rebar block you are giving the model/texture to.
1. Air Item Displays w/ Custom Model Data - Rebar Block State Definition    
    a. Most rebar blocks just use a vanilla block to represent them.    
    b. All blocks by default have an [item display] tied to them that uses the air item model, which makes it render invisible. (Some blocks may disable this entity however, those blocks you will likely use method 2)    
    c. The [item display] also has custom model data with the rebar block id & block state properties, if applicable    
    d. To give it a custom model, a resource pack simply adds a model override based on that custom model data, making people without resource packs see nothing, but people with resource packs see custom models.    
    e. The item display is scaled perfectly to wrap around the vanilla block and hide it, only showing the custom model    
2. Block Specific Item Displays w/ Custom Model Data - TBA    
    a. Some rebar blocks don't use vanilla blocks and instead use invisible blocks & display entities    
    b. These display entities then use actual items (not air) which may also have unique custom model data, allowing you to texture it that way.

**Not all rebar addons will support complex custom textures**, rebar adds basic default support, such as method #1, but if an addon goes method #2, they may not add custom model data to the entities which means you simply cannot give it a custom model. If you don't know if you can or cannot, talk to the addon developer!.

## Subfolders
You can assume if it says to put `<something>.json` under `input/assets/<addon>/<some_folder>` that you can put the file under subfolders of `<some_folder>/` as well.

# Method 1 - Rebar Block State Definition

## Whats the Point
You may be wondering why you would even want to use this system, why not just do it yourself.
There are 3 main reasons:
1. Effort
    a. If you are trying to support block states for rebar blocks, say a lever, it takes a gargantuan effort to do by hand.
2. Maintainability
    a. Even if you get past the initial hurdle of creating aaaaaalll of the model definition conditions you need, the moment you need to make any changes, it is another struggle.
3. Organization
    a. Because custom block models are done using the air item model, **all** rebar blocks using the system will be defined in a **single** json file.
    b. As you might imagine this file will get very massive, very fast.

You may still be skeptic about how much effort this actually would take to do manually, so let's look at a real example.    
In [pylon], there is a block called the "manual core drill lever", which is just a lever block used in a multiblock structure.
If you wanted to support giving it a custom model **and** support it's block states. This is the entry you would have to add to the vanilla air [item model definition]
<details> 
<summary>Click to expand/close</summary>

```json
{
  "when": "pylonbase:manual_core_drill_lever",
  "model": {
    "type": "minecraft:select",
    "property": "custom_model_data",
    "index": 1,
    "cases": [
      {
        "when": "facing=east",
        "model": {
          "type": "minecraft:select",
          "property": "custom_model_data",
          "index": 2,
          "cases": [
            {
              "when": "face=ceiling",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180_y270"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180_y270"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=floor",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_y90"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_y90"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=wall",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90_y90"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90_y90"
                    }
                  }
                ]
              }
            }
          ]
        }
      },
      {
        "when": "facing=north",
        "model": {
          "type": "minecraft:select",
          "property": "custom_model_data",
          "index": 2,
          "cases": [
            {
              "when": "face=ceiling",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180_y180"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180_y180"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=floor",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=wall",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90"
                    }
                  }
                ]
              }
            }
          ]
        }
      },
      {
        "when": "facing=south",
        "model": {
          "type": "minecraft:select",
          "property": "custom_model_data",
          "index": 2,
          "cases": [
            {
              "when": "face=ceiling",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=floor",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_y180"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_y180"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=wall",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90_y180"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90_y180"
                    }
                  }
                ]
              }
            }
          ]
        }
      },
      {
        "when": "facing=west",
        "model": {
          "type": "minecraft:select",
          "property": "custom_model_data",
          "index": 2,
          "cases": [
            {
              "when": "face=ceiling",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x180_y90"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x180_y90"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=floor",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_y270"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_y270"
                    }
                  }
                ]
              }
            },
            {
              "when": "face=wall",
              "model": {
                "type": "minecraft:select",
                "property": "custom_model_data",
                "index": 3,
                "cases": [
                  {
                    "when": "powered=false",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_x90_y270"
                    }
                  },
                  {
                    "when": "powered=true",
                    "model": {
                      "type": "minecraft:model",
                      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on_x90_y270"
                    }
                  }
                ]
              }
            }
          ]
        }
      }
    ]
  }
}
```

</details>

As you can see, it's **massive**. You may also notice there are a LOT of different models needed for the different rotations,    
you would have to create all of those model variants yourself.    

Now if you compare it to the rebar block state definition you would use instead    
<details>
<summary>Click to open/close</summary>

```json
{
  "author": "Pandicka",
  "properties": ["facing", "face", "powered"],
  "variants": {
    "face=ceiling,facing=east,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 180,
      "y": 270
    },
    "face=ceiling,facing=east,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 180,
      "y": 270
    },
    "face=ceiling,facing=north,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 180,
      "y": 180
    },
    "face=ceiling,facing=north,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 180,
      "y": 180
    },
    "face=ceiling,facing=south,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 180
    },
    "face=ceiling,facing=south,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 180
    },
    "face=ceiling,facing=west,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 180,
      "y": 90
    },
    "face=ceiling,facing=west,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 180,
      "y": 90
    },
    "face=floor,facing=east,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "y": 90
    },
    "face=floor,facing=east,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "y": 90
    },
    "face=floor,facing=north,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever"
    },
    "face=floor,facing=north,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on"
    },
    "face=floor,facing=south,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "y": 180
    },
    "face=floor,facing=south,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "y": 180
    },
    "face=floor,facing=west,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "y": 270
    },
    "face=floor,facing=west,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "y": 270
    },
    "face=wall,facing=east,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 90,
      "y": 90
    },
    "face=wall,facing=east,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 90,
      "y": 90
    },
    "face=wall,facing=north,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 90
    },
    "face=wall,facing=north,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 90
    },
    "face=wall,facing=south,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 90,
      "y": 180
    },
    "face=wall,facing=south,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 90,
      "y": 180
    },
    "face=wall,facing=west,powered=false": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever",
      "x": 90,
      "y": 270
    },
    "face=wall,facing=west,powered=true": {
      "model": "pylonbase:block/machines/simple_machines/manual_core_drill_lever_on",
      "x": 90,
      "y": 270
    }
  }
}
```

</details>
You can tell the difference, the rebar block state definition will generate all of the many nested cases and possibilities, and will automatically create any variants needed for the model based on the rotations you supply in it.    

## Using Rebar Block State Definitions
Just like with [rebar item definitions] for block models you want a rebar block state definition which is a `.json` file defining how the block model should be setup.     
All rebar block state definitions fall under the `input/assets/<addon>/blocks` folder.

1. Create the definition file for your rebar item at `input/assets/<addon>/blocks/<id>.json`, for example, the bronze block from pylon would be `input/assets/pylon/blocks/bronze_block.json`.

2. Copy & paste the json below into your newly created file, all definitions will have different contents, but they all start from the same place.
```json
{
    "author": "AUTHORS_NAME"
}
```
`"author"` is an optional field where you can give credit to whomever made the model/textures for the item.    

> [!NOTE]
> If for some reason you cannot name the file after the id of the block    
> then you can manually define the id inside of the definition json     
> under ``"id": "<whatever-the-id-is>"``. You might need to do this    
> if it contains characters unsupported in file names, or if there   
> is a collision of id's somehow.

After you've created your rebar block state definition, you'll setup the model/variants.   
If you're unsure what kind of model you're using, check out [Generated Cube Model] first.
- [Generated Cube Model]
- [Simple Block Model]
- [Advanced Block Model]

## Generated Cube Model
Lots of pylon blocks are simple blocks that only need a singular block side texture used on all 6 sides of a cube.
If that's all you need, then this is the type for you.

1. First you need to actually get your texture, whether you're making it yourself, a friend's making it, whatever, you just need to actually get your block side texture, specifically in `.png` format. If it isn't a `.png` there are lots of online converters you can use to make it such.
2. After you have your texture, you need to put it under the block textures folder, `input/assets/<addon>/textures/block/` with the **same name** as your rebar block state definition.   
    a. If your definition is under any subfolders, its recommended to put the texture under the same folders, but it is not required.   
    b. This is the same place you normally put block textures, the important part is that it has the same name as your rebar block state definition.
> For example, a definition at `input/assets/pylon/blocks/bronze_block.json` would have a texture at `input/assets/pylon/textures/block/bronze_block.png`

And that's all it takes, no need to create a dedicated model file or define anything variants or properties in your definition, as long as you have a texture `.png` with the same name as the block state definition, the generator will do the rest of the work for you.

Next you may want to continue [Adding Assets] or go on to [Pack Generation]

## Simple Block Model
Some pylon blocks won't have any block states (if they do, and you want to support them, see [Advanced Block Model])    
But you may want a model more complicated than a cube with the same texture on all sides, if thats the case    
this is the type you need.    

One thing to note, even though this is being used to represent a block, the actual model you are using **is still an item model**.    
If you are using [Blockbench] or any similar tool to make your model, it is an item model, not an actual block model.    

1. First, create your [model] and any texture's you need, This should be a `.json` file and `.png` texture(s) (if any are needed).
    a. When making the model make sure you save any of the textures somewhere under the `inputs/assets/<addon>/textures/block/` folder
2. Put the model under `input/assets/<addon>/models/block/`
    a. You can name the model whatever you want but it's recommended to name it the same as your rebar block state definition

If your model has the same id/name as the rebar block state definition, you don't need to do anything further, the generator will detect that the model exists and use it for the rebar block state definition.
> For example, a definition at `input/assets/pylon/blocks/mixing_pot.json` and model at `input/assets/pylon/models/block/mixing_pot.json`

If your model **does not** have the same id/name ad the definition, then you need to add the default "variant" to your rebar block state definition.    
This is done in the same way as [vanilla block state definitions]

Simply copy the text below and add it to your rebar block state definition.
```json
"variants": {
    "": {
        "model": "<addon>:block/<model_path>"
    }
}
```
Replace the `<addon>` and `<model_path>` to point at your block model, and you're done!

> For example, a definition for `input/assets/pylon/blocks/mixing_pot.json` with a model at `input/assets/pylon/models/block/my_mixing_pot.json`
> Might look like so:
> ```json
> {
>     "author": "AnAuthorsName",
>     "variants": {
>         "": {
>             "model": "pylon:block/my_mixing_pot"
>         }
>     }
> }
> ```

Now you may want to continue [Adding Assets] or go on to [Pack Generation]

## Advanced Model
Finally for any more complicated rebar items, that have block states that you want to take advantage of, this is how you do that.    
The format for these follows [vanilla block state definitions] almost entirely. There are 2 distinct differences.
1. Rebar block state definitions **do not** support `multipart` block state definitions. It only supports `variants` based definitions.
2. Rebar block state definitions have an additional field, `properties`, which is used for validation.

> [!NOTE]
> If you do not know what all of the block state properties the rebar block has    
> Right click a placed block down using rebar's debug stairs, it will output    
> the item used for the block model, you can view the states by looking under the item > components > custom model data > strings

1. Once you know what the block state properties are, create the `variants` the same way you do for [vanilla minecraft resource packs](https://minecraft.wiki/w/Blockstates_definition#JSON_format)
You may find it helpful to copy the block state definition for the vanilla block that the pylon block uses. (For example the core drill lever used in the earlier example is nearly 1:1 copied from the vanilla block state definition)   
You can find the vanilla definitions under in `assets/minecraft/blockstates/<vanilla_block_id>.json`, if you know how to access vanilla Minecraft's assets.
    a. Make sure any textures or models you made/are using for this rebar block are stored under `input/assets/<addon>/models/block/` and `input/assets/<addon>/textures/block/` respectively
2. Then add `properties` to your rebar block state definition, I'd recommend putting it at the top of the file, above `variants` but below `author`
This should be a list of **all* block state properties the rebar block has, and it should be ordered the same way you saw it ordered in the custom model data.

After you've done that, you should be good to go.
> For example, here's what this looked like for pylon's old magic altar
> ```json
> {
>   "author": "Pandicka",
>   "properties": ["type"],
>   "variants": {
>     "type=bottom": {
>       "model": "pylonbase:block/machines/simple_machines/magic_altar"
>     },
>     "type=top": {
>       "model": "pylonbase:block/machines/simple_machines/magic_altar_top"
>     }
>   }
> }
> ```

Next you may want to continue [Adding Assets] or go on to [Pack Generation]

[pylon]: https://github.com/pylonmc/pylon
[getting started]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Getting-Started
[Adding Assets]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Assets
[adding custom item models]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Custom-Item-Models
[rebar item definitions]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Adding-Custom-Item-Models#rebar-item-definition
[Pack Generation]: https://github.com/pylonmc/rebar-pack-generator-template/wiki/Pack-Generation

[Generated Cube Model]: #Generated-cube-model
[Simple Block Model]: #Simple-block-model
[Advanced Block Model]: #Advanced-block-model

[vanilla block state definitions]: https://minecraft.wiki/w/Blockstates_definition
[item display]: https://minecraft.wiki/w/Display#Item_Displays
[item model definition]: https://minecraft.wiki/w/Items_model_definition
[item model]: https://minecraft.wiki/w/Model#Item_models
[custom model data]: https://minecraft.wiki/w/Data_component_format#custom_model_data
[advanced tooltips]: https://minecraft.wiki/w/Debug_hotkey#List_of_debug_hotkeys

[confetti popper]: https://github.com/pylonmc/pylon-resource-pack/tree/input/assets/pylon/items/tools/confetti_popper.json

[Blockbench]: https://www.blockbench.net/