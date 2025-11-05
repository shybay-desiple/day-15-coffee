MENU = {
    "espresso": {
        "ingredients": {
            "water": 50,
            "coffee": 18,
        },
        "cost": 1.5,
    },
    "latte": {
        "ingredients": {
            "water": 200,
            "milk": 150,
            "coffee": 24,
        },
        "cost": 2.5,
    },
    "cappuccino": {
        "ingredients": {
            "water": 250,
            "milk": 100,
            "coffee": 24,
        },
        "cost": 3.0,
    }
}

resources = {
    "water": 300,
    "milk": 200,
    "coffee": 100,
}



def val (mon):

    quarters = 0
    dimes = 0
    nickles = 0
    pennies = 0
    ttm = 0
    gai = 0
    while gai == 0:
        coin = input( "input coin")
        coin = float(coin)
        if coin == 0.25 or coin == 0.01 or coin == 0.05 or coin == 0.10:
            ttm += coin
            if coin == 0.25:
                quarters += 1
            if coin == 0.10:
                dimes += 1
            if coin == 0.05:
                nickles += 1
            if coin == 0.01:
                pennies += 1
            print(f"{quarters}quarters,\n {dimes}dimes,\n {nickles}nickles,\n {pennies}pennies")

        else:
            print("put coorect money")

        if ttm == mon:
            gay = 1
            print(f"u put {ttm}")
            print("take drink ")
        if ttm < mon:
            print( f"u put {ttm}")
            print("add more coin")
        if mon == coin:
            print("take drink ")
            gay = 1
        if ttm  >  mon:
            ret = ttm - mon
            ttm -=ret
            print(f"takw chaneg{ret}")
            print("take drink ")
            gay= 1
    return ttm



owater =300
omilk = 200
ocoffee = 100
money = 0
tmoney = 0
game =0
print(f"your res  water {owater},milk {omilk},coffee {ocoffee}")
print(f"account {tmoney}")

while game == 0:
    ask = input("what you need e ,l,c").lower()
    if ask == "e":
        water = 50
        coffee =  18
        owater -=water
        ocoffee -= coffee
        money = 1.5

        print(f"money you have to pay{money}")

        if owater < 0 or ocoffee < 0 or omilk  < 0:
            game = 1
            print("refilll check")
            print(owater, omilk, ocoffee)
            print(f"account {tmoney}")
        else:
            tmoney += val(money)


    if ask == "l":
        water = 200
        milk =  150
        coffee = 24
        owater -=water
        omilk -= milk
        ocoffee -= coffee
        money = 2.5

        print(f"money u pay {money}")
        if owater <0 or omilk <0 or  ocoffee < 0:
            game = 1
            print("refil check")
            print( owater,omilk,ocoffee)
            print(f"account {tmoney}")
        else:
            tmoney += val(money)


    if ask == "c":
        water = 250
        milk =  100
        coffee = 24
        owater -=water
        omilk -= milk
        ocoffee -= coffee
        money = 3

        print(f"money u pay{money}")

        if owater <0 or omilk < 0 or  ocoffee < 0:
            game = 1
            print("refil check")
            print( owater,omilk,ocoffee)
            print(f"account {tmoney}")
        else:
            tmoney += val(money)








