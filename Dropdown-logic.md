chevron: {
    colors : {
        primary: , 
        secondary: 
    }
}

// choose if you want 1, 2, or 3 colors at beginning


singleColor: {
    totalLength: {
        4: 125,
        5: 150,
        6: 200,
        8: 300, 
        10: 500
    },
    handleLength: {
        8: 0,
        10: 0,
        12: 5
    },
    thong: {
        primaryColor: 1
    },
    handle: [checkerboard, whipmakersPlait, birdsEye],
    transitionKnot: {
        // user chooses 1/2 color knot
        // choose colors here
        colorNum {
            1: {
                colorChoice: [colorsGoHere]
                knotStyle: [herringBow, twoPassHerringBow]
            },
            2: {
                colorChoice: [colorsGoHere],
                knotStyle: [herringBow, twoPassHerringBow]
            }
        }
    },
    heelKnot: {
        // user chooses 1/2 color knot
        // choose colors here
        colorNum {
            1: {
                colorChoice: [colorsGoHere]
                knotStyle: [herringBow, twoPassHerringBow]
            },
            2: {
                colorChoice: [colorsGoHere],
                knotStyle: [herringBow, twoPassHerringBow]
            }
        }
    },
    waxed: {
        yes: true,
        no: false
    }
}, 
twoColor: // All 2 color thong options: Chevron, Striped, Split, Matchstick, offset strands, double accent
    {totalLength: 
        {
            4: 125,
            5: 150,
            6: 200,
            8: 300, 
            10: 500
        },
        handleLength: {
            8: 0,
            10: 0,
            12: 5
        },
        thong: {
            pattern: [chevron, striped, split, matchstick, offsetStrands, doubleAccent],
            primaryColor: [colorsGoHere],
            secondary: [colorsGoHere]
        },
        handle: { // if split, then all patterns available. else, only whipmakersPlait available
            checkerboard: 0,
            whipmakersPlait: 0,
            birdsEye: 0,
            custom: 75,
        },
        transitionKnot: {
            // user chooses 1/2 color knot
            // choose colors here
            colorNum {
                1: {
                    colorChoice: [colorsGoHere]
                    knotStyle: [herringbone, twoPass, gauchoFan]
                },
                2: {
                    colorChoice: [colorsGoHere],
                    knotStyle: [herringbone, twoPass, gauchoFan, pineapple]
                }
            }
        },
        heelKnot: {
            // user chooses 1/2 color knot
            // choose colors here
            colorNum {
                1: {
                    colorChoice: [colorsGoHere]
                    knotStyle: [herringbone, twoPass, gauchoFan]
                },
                2: {
                    colorChoice: [colorsGoHere],
                    knotStyle: [herringBow, twoPass, gauchoFan, pineapple]
                }
            }
        },
        waxed: {
            yes: true,
            no: false
        }
    }
    threeColor:
    { totalLength: 
        {
            4: 125,
            5: 150,
            6: 200,
            8: 300, 
            10: 500
        },
        handleLength: {
            8: 0,
            10: 0,
            12: 5
        },
        thong: {
            pattern: [threeColorChevron, threeColorSplit, threeColorStriped, splitWithChevron],
            primaryColor: [colorsGoHere],
            secondary: [colorsGoHere],
            tertiaryColor: [colorsGoHere]
        },
        handle: { // if split, then all patterns available. else, only whipmakersPlait available
            twoColorCheckerboard: 0, // if threeColorStriped, offer this, else only whipmakersPlait
            whipmakersPlait: 0,
        },
        transitionKnot: {
            // user chooses 1/2 color knot
            // choose colors here
            colorNum {
                1: {
                    colorChoice: [colorsGoHere]
                    knotStyle: [herringbone, twoPass, gauchoFan]
                },
                2: {
                    colorChoice: [colorsGoHere],
                    knotStyle: [herringbone, twoPass, gauchoFan, pineapple]
                }
            }
        },
        heelKnot: {
            // user chooses 1/2 color knot
            // choose colors here
            colorNum {
                1: {
                    colorChoice: [colorsGoHere]
                    knotStyle: [herringbone, twoPass, gauchoFan]
                },
                2: {
                    colorChoice: [colorsGoHere],
                    knotStyle: [herringBow, twoPass, gauchoFan, pineapple]
                }
            }
        },
        waxed: {
            yes: true,
            no: false
        }
    }


    let totalLength = lengthChoiceFromDropdown;
    let handleLength = handleChoiceFromDropdown;
    let customization = customizationSelection; // if customization is true, then user needs to contact Gerrit to finish order.

    let totalCost = totalLength + handleLength + custom;