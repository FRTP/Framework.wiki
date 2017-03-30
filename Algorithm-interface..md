# Algorithm interface.

    class Algorithm:
        def __init__(self):
            pass
    
        def fit(self, pd_frames_list, names_list):
            # Here must be some clever training
            #   algorithm according to historical data.
            # todo : something clever.
            pass
    
        def step(self, pd_frame_row_list, names_list, current_balance):

            # use_somehow_pd_frame_row_list = pd_frame_row_list
            # use_somehow_current_balance = current_balance

            # We'll use a dumb way to buy assets for example at each step.
            assets_to_buy = names_list
            counts_to_buy = np.ones(len(names_list))
    
            return (assets_to_buy, counts_to_buy)

## There are two essential methods we need:
### 1.  FIT
_**def fit(self, pd_frames_list, names_list)**_

Here we provide your algorithm with historical data in specific format.
This method is needed to train your algorithm and make it able to predict something.

### Arguments:

_@param **pd_frames_list**_
where each element in the list is pandas dataframe in following format (just like Yahoo Finance provides us):

   ____________________________________________________________  
  | Date       | Open | High | Low | Close | Volume | Adj close| 
  | -----------|------|------|-----|-------|--------|----------| 
  | 2000-02-18 | 32.2 | 45.7 | ... |  ...  |  ....  |   ...    | 
  |------------|------|------|-----|-------|--------|----------| 
  | %Y-%m-%d   | ...  | ...  | ... |  ...  |  ....  |   ...    |

Each dataframe is representation of historical data of ONE asset. Names of assets we consider are provided by 'names_list' argument.

_@param **names_list**_
is the list of names of assets respectively to the 'pd_frames_list' argument.

**_Return value_** : None

### 2. STEP
_**def step(self, pd_frame_row_list, names_list, current_balance):**_

This method provides your algorithm with up-to-date assets prices and current balance. Here you must return beneficial way to buy/sell assets now. To be more exact you must return how many assets of each type we should buy.

_@param **pd_frame_row_list**_ 
one row of pandas dataframe (e.g. for today) for each asset provided (list of dataframes that consist of one row). According to it your algorithm must choose the most beneficial way to buy assets today.

_@param **names_list**_
is the list of names of assets respectively to 'pd_frame_row_list' argument.

_@param **current_balance**_
amount of money we currently have. We hope your algorithm will work better having that.

**_Return value_** : tuple of two lists - names and counts : (assets_names_to_buy, assets_counts_to_buy) , i.e.
(['sberbank', 'rosneft'], [4, 0])