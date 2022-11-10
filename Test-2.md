        item.BemerkungOriginal = item.Bemerkung;
        item.BemerkungEdit = item.Bemerkung;

        inventoryStockList.ToList().ForEach(x => x._isOpen = false);