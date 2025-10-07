using Deedle;
using System;
using System.Collections.Generic;
using System.IO;
using System.Linq;

public static class TradeTransformerFinal
{
    public static void Transform(string inputFilePath, string outputFilePath)
    {
        var pm = Frame.ReadCsv(inputFilePath);

        // Pre-extract or map columns once
        var col3  = pm.GetColumn<string>("Column3");
        var col5  = pm.GetColumn<string>("Column5").SelectValues(v => v.Split(' '));
        var col8  = pm.GetColumn<string>("Column8");
        var col9  = pm.GetColumn<string>("Column9");
        var col10 = pm.GetColumn<string>("Column10");
        var col11 = pm.GetColumn<string>("Column11");
        var col13 = pm.GetColumn<string>("Column13");
        var col14 = pm.GetColumn<string>("Column14");
        var col16 = pm.GetColumn<string>("Column16");

        // Derived, vectorized fields
        var tradeDate    = col5.Select(v => v.ElementAtOrDefault(0) ?? "");
        var tradeTime    = col5.Select(v => v.ElementAtOrDefault(1) ?? "");
        var securityType = col16.SelectValues(MapSecurityType);
        var marketSide   = col9.SelectValues(MapMarketSide);
        var details      = CreateDetails(col8, col10, col11, col13);

        // --- Elegant declarative frame build ---
        var trade = new FrameBuilder
        {
            ["Exchange"]     = Const("NYSE"),
            ["SecurityType"] = securityType,
            ["MessageType"]  = Const("TRADE"),
            ["TradeDate"]    = tradeDate,
            ["TradeTime"]    = tradeTime,
            ["TradeID"]      = col3,
            ["MarketSide"]   = marketSide,
            ["Symbol"]       = col10,
            ["Blank1"]       = Const(""),
            ["Blank2"]       = Const(""),
            ["Price"]        = col13,
            ["Currency"]     = col14,
            ["Volume"]       = col14,
            ["Value"]        = col13,
            ["Blank3"]       = Const(""),
            ["Interval"]     = Const("Interval"),
            ["AccountType"]  = Const("H"),
            ["Broker"]       = col8,
            ["Blank4"]       = Const(""),
            ["OrderType"]    = Const("M"),
            ["Details"]      = details
        }.ToFrame();

        trade.SaveCsv(outputFilePath, includeRowKeys: false, separator: '|');
    }

    // --- Helper utilities ---
    private static Series<int, string> Const(string value) => new Series<int, string>(value);

    private static Series<int, string> CreateDetails(
        Series<int, string> bk,
        Series<int, string> sy,
        Series<int, string> cc,
        Series<int, string> xp)
    {
        var aligned = Frame.ZipColsAll(bk, sy, cc, xp, fillValue: "");
        return aligned.SelectValues(t =>
        {
            var (b, s, c, x) = (t.Item1, t.Item2, t.Item3, t.Item4);
            return $"bk={b};eb={b};alg={b};sy={s};xp={x};cc={c}";
        });
    }

    private static string MapSecurityType(string s) =>
        s switch { "16A" => "EQUITY", "16B" => "FUTURE", _ => "UNKNOWN" };

    private static string MapMarketSide(string s) =>
        s switch { "1" => "BUY", "2" => "SELL", _ => "UNKNOWN" };
}

// --- FrameBuilder helper for declarative construction ---
public class FrameBuilder : Dictionary<string, Series<int, string>>
{
    public Frame<string, string> ToFrame() =>
        new Frame<string, string>(this.Select(kv => KeyValue.Create(kv.Key, kv.Value)));
}