The funcion `match_dataphy` combines phylogeny and data to ensure that tips in phylogeny match data
and that observations with missing values are removed.

> This function uses all variables provided in the 'formula' to match data and phylogeny. To avoid cropping the full dataset, 'match_dataphy' searches for NA values only on variables provided by formula. Missing values on other variables, not included in 'formula', will not be removed from data.

``` r
library(sensiPhy)
#> Loading required package: ape
#> Loading required package: phylolm
#> Loading required package: ggplot2
# Load data:
data(alien)
# Match data and phy based on model formula:
comp.data <- match_dataphy(gestaLen ~ homeRange, data = alien$data, alien$phy[[1]])
#> Warning in match_dataphy(gestaLen ~ homeRange, data = alien$data, alien
#> $phy[[1]]): NA's in response or predictor, rows with NA's were removed
#> Warning in match_dataphy(gestaLen ~ homeRange, data = alien$data, alien
#> $phy[[1]]): Some phylo tips do not match species in data (this can be due
#> to NA removal) species were dropped from phylogeny or data
#> Used dataset has  49  species that match data and phylogeny
# With a `multiphylo` tree:
comp.data2 <- match_dataphy(homeRange ~ homeRange, data = alien$data, alien$phy)
#> Warning in match_dataphy(homeRange ~ homeRange, data = alien$data, alien
#> $phy): NA's in response or predictor, rows with NA's were removed
#> Warning in match_dataphy(homeRange ~ homeRange, data = alien$data, alien
#> $phy): Some phylo tips do not match species in data (this can be due to NA
#> removal) species were dropped from phylogeny or data
#> Used dataset has  52  species that match data and phylogeny
# Check combined data:
knitr::kable(comp.data$data)
```

|                               | family            |   adultMass|  gestaLen|    homeRange|      SD\_mass|  SD\_gesta|    SD\_range|
|-------------------------------|:------------------|-----------:|---------:|------------:|-------------:|----------:|------------:|
| Tachyglossus\_aculeatus       | Tachyglossidae    |    4020.767|    28.375|    0.9991117|    1218.29240|   4.199500|    0.7922419|
| Ornithorhynchus\_anatinus     | Ornithorhynchidae |    1458.208|    15.000|    0.1120000|     180.81779|   2.160000|    0.0430000|
| Ondatra\_zibethicus           | Cricetidae        |    1135.014|    27.100|    0.0044500|     388.17479|   3.333300|    0.0000000|
| Myocastor\_coypus             | Myocastoridae     |    6135.768|   131.737|    0.0376000|     546.08335|   3.425162|    0.0156771|
| Marmota\_monax                | Sciuridae         |    3747.182|    31.600|    0.0333582|     528.35266|   2.275200|    0.0429752|
| Tamiasciurus\_hudsonicus      | Sciuridae         |     209.452|    35.724|    0.0117357|      23.66808|   3.072264|    0.0072091|
| Sciurus\_carolinensis         | Sciuridae         |     538.715|    44.100|    0.0270056|      49.02307|   0.220500|    0.0470268|
| Sciurus\_vulgaris             | Sciuridae         |     649.843|    40.545|    0.0818883|     223.54599|   3.649050|    0.1449527|
| Glis\_glis                    | Gliridae          |     146.000|    27.750|    0.0030500|      21.17000|   2.747250|    0.0025500|
| Lepus\_arcticus               | Leporidae         |    4166.869|    52.000|   18.9500050|     145.84042|   0.988000|   16.0499950|
| Lepus\_timidus                | Leporidae         |    3048.556|    50.133|    1.0090000|     408.50650|   0.100266|    0.1200000|
| Lepus\_europaeus              | Leporidae         |    3934.287|    41.200|    1.1241550|     605.88020|   1.606800|    1.2592213|
| Daubentonia\_madagascariensis | Daubentoniidae    |    2634.074|   165.750|    0.2893750|     213.35999|   5.304000|    0.3792628|
| Ovis\_canadensis              | Bovidae           |   81829.394|   177.088|   22.9816067|   35513.95700|   5.843904|    4.4763964|
| Capra\_hircus                 | Bovidae           |   45689.284|   158.000|  176.8260900|   23027.39914|   8.374000|  132.8704278|
| Ammotragus\_lervia            | Bovidae           |   97562.268|   152.227|   11.0133367|   39902.96761|  18.571694|    9.3912932|
| Oreamnos\_americanus          | Bovidae           |   73490.939|   174.089|   22.9285800|   26456.73804|  14.971654|    1.0514030|
| Bos\_taurus                   | Bovidae           |  590397.500|   280.500|   17.9750000|  295198.75000|   2.524500|    5.7347079|
| Alces\_alces                  | Cervidae          |  461860.313|   235.840|  182.3697044|  115465.07825|   9.669440|  226.7850513|
| Odocoileus\_hemionus          | Cervidae          |   87031.783|   204.836|   14.5387520|   25326.24885|   3.277376|   16.2703626|
| Odocoileus\_virginianus       | Cervidae          |   78331.245|   205.069|    2.6916700|   28199.24820|  14.764968|    0.2033300|
| Axis\_axis                    | Cervidae          |   68752.082|   230.222|    1.8092367|   13819.16848|  11.971544|    1.3112559|
| Axis\_porcinus                | Cervidae          |   37015.550|   221.938|    0.7000000|    5108.14590|  19.308606|    0.1000000|
| Cervus\_nippon                | Cervidae          |   66598.688|   222.553|    2.9257450|   38427.44298|   8.457014|    2.0742550|
| Dama\_dama                    | Cervidae          |   59049.963|   229.623|    2.2787525|   15884.44005|   9.184920|    2.9084486|
| Moschus\_moschiferus          | Moschidae         |   13357.143|   171.000|    0.8516667|    1215.50001|  27.189000|    0.9905414|
| Antilocapra\_americana        | Antilocapridae    |   46892.188|   247.944|   10.9361500|    6986.93601|  11.901312|    5.2666490|
| Sus\_scrofa                   | Suidae            |   82160.027|   117.735|    5.7871275|   31138.65023|   6.004485|    6.1376236|
| Mustela\_putorius             | Mustelidae        |     952.942|    41.063|    0.8729158|     188.68252|   0.739134|    0.8328026|
| Mustela\_erminea              | Mustelidae        |     206.598|    54.519|    0.2205200|      98.13405|  19.408764|    0.3400689|
| Mustela\_nivalis              | Mustelidae        |      90.777|    37.891|    0.3641075|      37.40012|   4.433247|    0.5252465|
| Mephitis\_mephitis            | Mephitidae        |    2573.499|    64.717|    2.0949033|     707.71222|   2.653397|    1.4576314|
| Procyon\_lotor                | Procyonidae       |    7232.221|    63.911|    7.1197650|    2256.45295|   2.045152|    3.8152350|
| Canis\_latrans                | Canidae           |   12197.470|    61.821|   39.7382275|    2110.16231|   1.978272|   37.1539830|
| Nyctereutes\_procyonoides     | Canidae           |    4636.990|    61.450|    1.7072350|     978.40489|   2.396550|    0.8172350|
| Vulpes\_vulpes                | Canidae           |    5077.005|    52.343|    7.1448013|     964.63095|   3.978068|   16.6391120|
| Vulpes\_lagopus               | Canidae           |    4260.696|    52.413|   19.6376689|    1218.55906|   1.048260|   12.0364612|
| Herpestes\_javanicus          | Herpestidae       |     720.714|    47.233|    0.2462257|     178.01636|   2.645048|    0.2516805|
| Desmana\_moschata             | Talpidae          |     428.875|    46.250|    0.0045000|      49.32062|   1.248750|    0.0000000|
| Erinaceus\_europaeus          | Erinaceidae       |     865.896|    35.556|    0.1438589|     282.28210|   2.417808|    0.1420654|
| Sorex\_cinereus               | Soricidae         |       4.198|    18.000|    0.0046864|       0.44079|   0.000000|    0.0000000|
| Trichosurus\_vulpecula        | Phalangeridae     |    2665.563|    17.660|    0.0450433|     455.81127|   1.130240|    0.0108214|
| Bettongia\_gaimardi           | Potoroidae        |    1680.472|    20.880|    0.4533350|      18.48519|   0.730800|    0.0033350|
| Macropus\_rufogriseus         | Macropodidae      |   16242.858|    30.182|    0.2436667|    2192.78583|   3.410566|    0.1470518|
| Macropus\_robustus            | Macropodidae      |   24879.172|    34.333|    1.6569700|    7861.81835|   0.480662|    0.9497399|
| Macropus\_giganteus           | Macropodidae      |   33630.005|    36.385|    1.8885950|   15268.02227|   0.254695|    2.4557433|
| Phascolarctos\_cinereus       | Phascolarctidae   |    7752.538|    32.775|    0.0150000|    2209.47333|   3.080850|    0.0075000|
| Perameles\_gunnii             | Peramelidae       |     810.000|    12.375|    0.0302500|      59.94000|   0.210375|    0.0124574|
| Didelphis\_marsupialis        | Didelphidae       |    1182.023|    13.600|    0.4161250|     177.30345|   0.734400|    0.4894138|

``` r
# Check phy:
plot(comp.data$phy)
```

![](http://i.imgur.com/IyH8Kdt.png)

``` r
# See species dropped from phy or data:
comp.data$dropped
#>  [1] "Mesocricetus_auratus"     "Castor_canadensis"       
#>  [3] "Hystrix_brachyura"        "Chinchilla_lanigera"     
#>  [5] "Marmota_bobak"            "Tamias_townsendii"       
#>  [7] "Atlantoxerus_getulus"     "Sciurus_niger"           
#>  [9] "Sciurus_aureogaster"      "Oryctolagus_cuniculus"   
#> [11] "Macaca_arctoides"         "Macaca_mulatta"          
#> [13] "Macaca_fascicularis"      "Ovis_ammon"              
#> [15] "Ovis_aries"               "Hemitragus_jemlahicus"   
#> [17] "Capra_ibex"               "Rupicapra_rupicapra"     
#> [19] "Ovibos_moschatus"         "Gazella_subgutturosa"    
#> [21] "Saiga_tatarica"           "Bubalus_bubalis"         
#> [23] "Tragelaphus_strepsiceros" "Capreolus_capreolus"     
#> [25] "Rangifer_tarandus"        "Rusa_timorensis"         
#> [27] "Cervus_elaphus"           "Rusa_unicolor"           
#> [29] "Camelus_bactrianus"       "Equus_hemionus"          
#> [31] "Mustela_sibirica"         "Mustela_lutreola"        
#> [33] "Neovison_vison"           "Nasua_nasua"             
#> [35] "Lycalopex_griseus"        "Felis_catus"             
#> [37] "Pseudocheirus_peregrinus" "Bettongia_lesueur"       
#> [39] "Macropus_eugenii"         "Macropus_parma"          
#> [41] "Petrogale_lateralis"      "Petrogale_penicillata"   
#> [43] "Thylogale_billardierii"   "Potorous_tridactylus"    
#> [45] "Lasiorhinus_latifrons"
```