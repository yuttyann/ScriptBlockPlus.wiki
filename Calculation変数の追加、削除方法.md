# **開発者向け Calculation変数の追加、削除方法**
APIの取得方法はこちら([APIとEventの使用方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/APIとEventの使用方法))

## CalculationValue実装クラスの作成
**[CalculationValue.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/script/option/other/Calculation.java)を実装してください。**
<pre>
public class Sample implements CalculationValue {

	@Override
	public double getValue(BaseOption baseOption) {
                return /* 値 */;
	}
}
</pre>

## BaseOption メソッドの「役割」
Optionの追加、削除方法を見てください([Optionの追加、削除方法](https://github.com/yuttyann/ScriptBlockPlus/wiki/Optionの追加、削除方法))

## Calculation変数の追加
addCalcVariable関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<br />
注意点はOptionと同じです。
追加する位置に注意してください。
<pre>
sbapi.addCalcVariable(String variableName, Sample.class);
</pre>

## Calculation変数の削除
removeCalcVariable関係のメソッドを詳しく知りたい場合は[ScriptBlockAPI.java](https://github.com/yuttyann/ScriptBlockPlus/blob/master/src/main/java/com/github/yuttyann/scriptblockplus/ScriptBlockAPI.java)を見てください。
<pre>
sbapi.removeCalcVariable(String variableName);
</pre>